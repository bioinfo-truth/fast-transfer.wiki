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

## 不落完整文件的候选方案（2026-11-16）

- **HTTPS Range 两遍读取 + 官方百度分片上传**：第一遍流式计算完整源 MD5 与各分片 MD5；核验 ENA 全文件 MD5 后按官方预创建，第二遍分片获取并上传，随后合并。须验证源站真实支持范围请求、响应长度、源版本和每片摘要；源改变或摘要不符立即中止。使用有界内存和持久的少量任务元数据，可限制载荷磁盘占用，但要读取源数据两遍；跨进程续传、远端分片过期与并发内存预算需实测。官方 [Go SDK](https://github.com/baidu-netdisk/baidu-drive-sdk-go) 的预创建接口要求分片摘要，不能推断单次未知流可直接调用。该方案尚未完成端到端验证。
- **ascp stdout + 自定义分片上传**：[IBM 文档](https://www.ibm.com/docs/en/ahts/4.4.x?topic=line-using-standard-io-as-source-destination)描述了向 `stdio://` 下载的单文件模式，但所用客户端版本、ENA 端点、流中断恢复、顺序与数据完整性仍须验证。官方预创建需要分片摘要；可先读取一遍获取摘要再传第二遍，但 Aspera 任意位置续取不能假设可用。用占位摘要单遍预创建属于非文档保障的候选，必须验证账号、分片、失败恢复和完整回读，不能当成官方承诺。
- **ascp stdout → rclone rcat → OpenList WebDAV**：即使 rcat 有界内存，不等于目标端无缓存；当前测试版 OpenList 百度驱动的 WebDAV 路径会写入完整临时文件，详见 [内部复制研究](https://github.com/bioinfo-truth/fast-transfer/wiki/OpenList-Local-Source-Copy)。[rclone 文档](https://rclone.org/commands/rclone_rcat/)说明标准输入无法整体重试，是否可重试分片取决于后端。

零载荷磁盘仍可能有日志、任务元数据、swap 和系统缓存写盘；内存、源读取次数、重试状态及元数据必须分别限定。两遍方案如每次都先完成全量下载才能上传，端到端时间可能更长；仅完成片段重试需要源支持稳定随机读取。任务状态与文件交付须独立核验。

2026-11-16 的单文件 HTTPS 测试中，源站下载续传约 1.50 GiB（含一次连接错误重试及最终摘要计算）耗时 2358 秒；同一文件的 Local → 百度复制任务耗时约 330 秒。因此在该次测试的条件下，两遍读取预计会显著增加端到端时长；不能据此推断所有源站或 ascp 的速度。无完整文件落盘方案仍可作为低空间约束下的候选，优先验证单遍与有界分片缓存；不得假设百度接受非官方的预创建占位摘要。

## 后续通用订单流程

候选实现应将订单、文件清单、来源解析、下载器与百度投递分开：每个订单分配不可重复的内部任务编号与独立目标目录；客户订单号应映射为私有记录，不直接信任或拼接为网盘路径。下载器支持 HTTPS 与 Aspera 等不同来源，统一输出长度、源摘要及下载状态；上传和分享以订单为边界，确保任务隔离和重试安全。现有代码已有 HTTPS 任务与订单绑定原型；本次 Local → 百度复制仍是隔离实验脚本，这种组合尚未整合成通用生产流程。

订单调度器的本地代码已移除额外的 30 分钟源下载上限，改用当前授权窗口的剩余时间；本地回归测试覆盖同名文件的两个订单互不覆盖。授权窗口目前仍最多一小时，现有 HTTPS 下载器失败后会清理部分文件，aria2c/ascp 适配和长任务恢复尚未接入或部署。

本地任务代码新增 HTTPS 单次进程内有限断线续接：最多两次请求精确剩余 Range，检查响应范围与长度，并在最终验证源摘要后才能进入 source_verified。失败仍删除本次未验证文件；它不支持进程重启后的部分文件续传，也不是 aria2c/ascp 接入，尚未在真实源站或 VPS 部署验证。
