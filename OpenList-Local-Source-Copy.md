# OpenList 本地源文件内部复制到百度网盘

2026-11-15。研究目标是在保留 ascp 完整落地文件和源端校验的前提下，避免 OpenList WebDAV 上传产生第二份完整文件。本页为独立实验，不代表现有订单已切换方案。

## 原理和版本范围

对所测试的 OpenList v4.2.9：[WebDAV PUT](https://github.com/OpenListTeam/OpenList/blob/v4.2.9/server/webdav/webdav.go) 将 HTTP 请求体作为流交给目标驱动；[百度驱动](https://github.com/OpenListTeam/OpenList/blob/v4.2.9/drivers/baidu_netdisk/driver.go) 在无法获得可随机读取的文件时，先在配置的临时目录写入完整副本，再进行分片上传。因此仅将 rclone 的 `rcat` 换为 `copyto`，不能消除服务器端的这份缓存。

候选方案是将已完成且校验通过的源目录配置为 OpenList Local 存储，再由 OpenList 发起 Local 到百度存储的内部复制。该版本的 [Local 驱动](https://github.com/OpenListTeam/OpenList/blob/v4.2.9/drivers/local/driver.go)、[跨存储复制](https://github.com/OpenListTeam/OpenList/blob/v4.2.9/internal/fs/copy_move.go)与[流适配](https://github.com/OpenListTeam/OpenList/blob/v4.2.9/internal/stream/stream.go)组合使百度驱动可复用源文件的可寻址句柄，而不走上述整文件临时副本分支。这个路径的上传无需 rclone；不代表所有驱动、版本或设置均如此。驱动仍会读取源文件计算分片摘要并读取分片上传，不能免除源文件或磁盘读取。

## 独立验证

在隔离的 OpenList v4.2.9 实例中，使用随机不可压缩文件，分别测试 8 MiB 和 64 MiB 的 Local → 百度内部复制。两次均在上传后由独立客户端完整下载，回读 SHA-256 与源文件一致；64 MiB 测试的源文件实际分配 64 MiB。测试中每 20 毫秒采样一次该实例配置的 OpenList 临时目录，两次均未观察到文件或载荷占用。64 MiB 实例上传任务和目标大小检查正常结束。8 MiB 测试脚本因误解析目标元数据而以失败状态退出，随后通过独立客户端确认目标大小并完整回读匹配；不能将其脚本退出状态记为成功。

采样覆盖配置的临时目录，不覆盖所有文件系统位置，也不能排除采样间隙内创建并删除的文件。源码路径与本次结果相互支持，但这不是全系统零写盘证明。尚未验证真实 ascp 文件、数 GiB 至 15 GiB 大文件、异常重启恢复、不同版本或长期吞吐；没有与原接法做同条件性能对照。

## 后续接入条件

- ascp 先完成下载并按源数据的长度和 MD5 校验；复制期间保持源文件不可修改，直至任务完成并按交付策略核验。
- 限制 Local 存储可访问的目录与管理接口权限；独立保护凭据，不公开管理入口。
- 内部复制 API 的受理仅表示任务已创建：跟踪任务终态，核对目标账号、路径和大小，按策略做内容校验；结果未知时先核实，避免盲目重试、覆盖或删除源文件。
- 先用受控的大文件与中断场景验证，再考虑实际订单切换。未验证前按最坏情况预留容量；即使这条路径不产生第二份整文件，也须预算源文件、其他并发文件、部分下载、日志及其他缓存，并通过硬限额和空闲空间预留保护系统。

相关背景见 [Aspera、rclone 与 OpenList 的组合策略](https://github.com/bioinfo-truth/fast-transfer/wiki/Aspera-rclone-Strategy)及[OpenList 实测记录](https://github.com/bioinfo-truth/fast-transfer/wiki/OpenList-rclone-Test)。

## 2.37 GiB 真实 FASTQ 初步测试（2026-11-16）

独立实例中，ENA HTTPS 下载发生连接中断并续传；文件大小 2,546,619,565 字节，源 MD5 与 ENA 一致。Local → 百度复制任务约 329.6 秒，目标大小一致；配置的 OpenList 临时目录以 20 毫秒间隔采样未观察到文件。采样范围不覆盖整机。首次独立完整回读因客户端下载错误而失败，换方式重试进行中；因此本次云端内容完整性尚未确认。该实验未验证 ascp、异常重启恢复或更大文件。

补充：更换下载方式后，独立客户端完整回读了 2,546,619,565 字节，SHA-256 与源文件一致；首次回读客户端失败的记录仍保留。
