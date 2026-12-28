# 历史页进程磁盘读写量对照

基线 [8224a9af](https://github.com/Ray-lea/Argus/commit/8224a9afe3974e3826903db49c4b320aaf525386) 和修复 [c62af712](https://github.com/kiko-love/Argus/commit/c62af712ef310acfdd32f6c4e5239621d288e4d5)。本分支仅存放 PR 证据，未将这些文件放入修复分支。

## 固定输入下的历史表

在修复提交的 `disk_totals_do_not_extend_an_exited_process_to_the_end_of_the_frame` 测试中，进程 Steady 连续五秒共读写 40 MB，Burst 仅在第一秒读写 20 MB。每个版本各自关闭记录器，清缓存，执行 `table_sorted`。对照时在断言前将查询返回的表序列化为 JSON。该导出语句不在修复提交内。

[基线查询结果](base-table.json) · [修复后查询结果](fix-table.json)

两张图都用修复提交的 Argus 开发构建，在界面测试模式下通过 `historyTable` 加载对应版本的查询结果。界面和列设置相同，历史页切换到区间，按磁盘读写量降序排列。系统曲线使用仓库样本，因此仅截取进程表。图片由 Windows.Graphics.Capture 从 Argus 窗口捕获，使用项目自带窗口探针裁剪，zh-CN，浅色，820 × 760 逻辑像素，100% 缩放，十进制单位。两个步骤均通过 `history.tableGroups`、排序键和降序检查。

**基线数据**

![基线读回的 Burst 为 100 MB，排在第一位](before.png)

**修复后数据**

![修复后读回的 Steady 为 40 MB，排在第一位](after.png)

## Windows 子进程写入实验

[三轮数据](windows-disk.csv)记录 Windows 进程计数、实测采样时长、速率、帧跨度及历史写入量。实验环境为 Windows 11 x64 构建 26200、Rust 1.101.0 MSVC 和 Python 3.12。只在临时目录创建文件。进程覆写 8 MiB 后退出，将其原生计数计算出的速率放入五秒帧的第一次采样，后四次采样均无该进程。

下载 [windows-probe.patch](windows-probe.patch)，在支持原生进程磁盘计数的 Windows 11 构建 26100 或更高版本上，分别在两个版本的独立工作树中应用。确保 `python` 指向 Python 3，`$evidence` 指向下载目录。

```powershell
git apply "$evidence\windows-probe.patch"
cargo +1.101.0 test --locked -p argus-core --lib local_probe_worker_disk_delta -- --nocapture
```

先检查输出中的 `delta` 是否等于 8,388,608，再对比 `history`。写入速率基于实际计时，历史文件对速率量化，读回值会有小幅差异。基线在累计量断言处失败，修复后通过。

## 历史记录回放

[合成输入](disk.trace)含 600 份快照，每秒一份。每份有 32 个常驻模拟进程，每五秒出现一个只在一份快照中活动的模拟进程。在两个版本交替运行下面的命令。数据分为编译界面时的预跑（`during_build`）和编译结束后的三轮（`after_build`），可查看[各轮耗时](history-trace.csv)，单位为微秒。

```powershell
cargo +1.101.0 run --locked -p argus-core --example history -- --trace "$evidence\disk.trace"
```

对照使用相同的开发构建配置，结果仅供比较这组输入下的开销。
