# Aspera、rclone 与 OpenList 的组合策略

2026-11-13。用户希望比较 ascp 下载与 rclone、OpenList 的组合方式，兼顾时间和磁盘使用。实际订单、已完成文件及其他会话运行状态以[OpenList 实测记录](https://github.com/bioinfo-truth/fast-transfer/wiki/OpenList-rclone-Test)最新条目为准，不以本页时间戳推断当前实时进度。

## 方案比较

| 接法 | 载荷暂存与恢复 | 适用结论 |
| --- | --- | --- |
| ascp 落地完整文件 → `rclone copyto` → OpenList WebDAV | 存在完整源文件；OpenList 的目标驱动可能再建整文件临时缓存。ascp 可按所选策略恢复，rclone 可重读已完成的本地文件；不等于百度云端可跨进程续传。 | 首选：先核验源文件，再上传。确认远端后按策略清理，不使用无条件覆盖或删除。 |
| 同一接法，上传 A 时预下载 B | 可能同时存在 A 源文件、A 的 OpenList 副本及 B 的完整或部分文件；还需计入失败残留、预留、日志和旧缓存。 | 共享预算允许时进行有限流水，超预算则等待。不是把下载和上传都改为无限并发。 |
| ascp 标准输出 → `rclone rcat --size` → OpenList | 若当前 ascp 版本和源站支持单文件标准输出，可省掉源文件副本，但不一定省掉 OpenList 缓存；标准输入不能自动重放；ascp 标准输出模式及其中断恢复能力需按实际版本验证。 | 待确认特定版本、命令和资源限额；对大文件可靠性交付暂不优先。 |
| ascp 写入 `rclone mount` 挂载路径 | VFS 缓存取决于挂载模式，OpenList 驱动仍可能再缓存；上传错误和中断的阶段边界需要单独验证。 | 复杂度较高，现有任务不优先。 |

[ENA 官方说明](https://ena-docs.readthedocs.io/en/latest/retrieval/file-download.html)提供 Aspera 地址和认证方式；[IBM ascp 参考](https://www.ibm.com/docs/en/ahts/4.4.x?topic=atfcl-ascp-command-reference-4)说明 `-k` 恢复选项需要首次传输即指定，不同等级的恢复规则不同。真实切换等级可能导致重下，不能仅凭退出成功视为数据完整。应按 ENA 元数据核验文件长度和完整 MD5；SHA-256 为本地附加摘要。

[rclone rcat 官方文档](https://rclone.org/commands/rclone_rcat/)说明标准输入不可整流重试、`--size` 必须正确；[copyto 文档](https://rclone.org/commands/rclone_copyto/)说明目标存在时可能覆盖且可能因大小、时间或哈希判定跳过。同步工具的默认跳过／覆盖不能代替当前订单远端对象核验。`rclone move` 上传成功后会删除源文件，不能自动视为满足独立完整性及失败恢复策略。

## 现有实测与下一步

另一会话已在真实清单上使用 ascp、OpenList 和 rclone，并记录单路上传及预下载流水。其记录包含一次 ascp 返回成功且长度正确但源 MD5 不匹配，完整重下后通过；还记录不同续传等级切换导致部分源文件从头传输。因此源 MD5 和状态记录不可省略。以原会话的实时状态和[实测记录](https://github.com/bioinfo-truth/fast-transfer/wiki/OpenList-rclone-Test)为准，不由本页重启、修改其任务或推断最新进度。

以同一 VPS、同一源文件、相同并发和完整校验对照 HTTPS 与 ascp：记录源下载完整耗时（包括启动等待和重试）、上传 ACK 耗时、端到端时间、源端重复字节、内存、实际分配磁盘峰值。先单文件，再验证下载与上传重叠及上限，保留失败记录；按业务需要选择云端核验或完整回读，不能将尺寸或 API ACK 等同内容校验。可用参数和客户端许可按部署版本及源端核实。实际运行和测试结果不由此页推断。

## 减少第二份文件的候选方案

独立测试表明，在 OpenList v4.2.9 中通过 Local 存储内部复制到百度，可能复用已校验的本地源文件，避免 WebDAV 路径的整文件临时副本。8 MiB 和 64 MiB 测试已完整回读校验；更大文件、异常恢复与真实 ascp 文件仍待验证。详见 [OpenList 本地源文件内部复制](https://github.com/bioinfo-truth/fast-transfer/wiki/OpenList-Local-Source-Copy)。
