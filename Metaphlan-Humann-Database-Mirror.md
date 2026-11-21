# MetaPhlAn / HUMAnN 数据库代下载与网盘维护

2026-11-21 调研。项目定位为按用户请求从上游代下载并交付，百度网盘维护版本化文件供代下载交付使用；具体留存和复用方式待验证。不代表已下载、上传或完成兼容性验收。

## 官方文件及本次 HEAD 大小

| 组件 | 上游文件 | 字节数 |
| --- | --- | ---: |
| MetaPhlAn 最新版本指针（动态文件） | [mpa_latest](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/mpa_latest) | 随内容变化 |
| MetaPhlAn 4.2 最新指针所指 vJan26_202605 markers | [tar](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/mpa_vJan26_CHOCOPhlAnSGB_202605.tar)、[md5](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/mpa_vJan26_CHOCOPhlAnSGB_202605.md5) | 6,014,115,840 |
| 同版预构建 Bowtie2 索引 | [tar](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/bowtie2_indexes/mpa_vJan26_CHOCOPhlAnSGB_202605_bt2.tar)、[md5（按官方程序地址规则，访问待复核）](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/bowtie2_indexes/mpa_vJan26_CHOCOPhlAnSGB_202605_bt2.md5) | 41,742,510,080 |
| MetaPhlAn 4.1 的 vJun23_202403 markers | [tar](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/mpa_vJun23_CHOCOPhlAnSGB_202403.tar)、[md5](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/mpa_vJun23_CHOCOPhlAnSGB_202403.md5) | 3,316,336,640 |
| 同版预构建 Bowtie2 索引（可选择本地构建） | [tar](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/bowtie2_indexes/mpa_vJun23_CHOCOPhlAnSGB_202403_bt2.tar) | 22,989,752,320 |
| HUMAnN 4 alpha ChocoPhlAn full | [tar.gz](https://huttenhower.sph.harvard.edu/humann_data/chocophlan/chocophlan.v4_alpha.tar.gz) | 44,827,960,191 |
| ChocoPhlAn EC-filtered（可选，内容不同） | [tar.gz](https://huttenhower.sph.harvard.edu/humann_data/chocophlan/chocophlan_EC_FILTERED.v4_alpha.tar.gz) | 6,939,908,716 |
| HUMAnN 4 alpha UniRef90 EC-filtered DIAMOND | [tar.gz](https://huttenhower.sph.harvard.edu/humann_data/uniprot/uniref_ec_filtered/uniref90_annotated_v4_alpha_ec_filtered.tar.gz) | 935,489,519 |
| HUMAnN 4 alpha utility mapping | [tar.gz](https://huttenhower.sph.harvard.edu/humann_data/full_mapping_v4_alpha.tar.gz) | 2,820,250,341 |

上述大小为 HEAD 返回的 Content-Length，未完整下载或校验；Harvard URL 当时重定向至 Globus 数据服务器。MetaPhlAn 4.1.1 的 202403 更新修正了分类信息；[官方发布说明](https://github.com/biobakery/MetaPhlAn/releases/tag/4.1.1)。当日 [mpa_latest](https://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/mpa_latest) 指向 `mpa_vJan26_CHOCOPhlAnSGB_202605`，不是上述 4.1 数据库，不能照搬该动态文件作为 4.1 版本标记。[MetaPhlAn 最新发布](https://github.com/biobakery/MetaPhlAn/releases/latest)为 4.2.6。4.2 最初发布的数据库为 vJan25，当前上游指针已更新至 vJan26_202605；软件版本与数据库版本须分别记录。上述 4.2 文件 HEAD 可访问，但索引 md5 本次请求超时，其 URL 由[官方安装代码](https://github.com/biobakery/MetaPhlAn/blob/4.2.6/metaphlan/utils/database_controller.py)推导，尚未确认可用；所有文件均未完整下载或做运行验证。

HUMAnN [上游 master 下载清单](https://github.com/biobakery/humann/blob/e07b3a34d0b94c09a8ac5d28ff95009611178be2/humann/tools/humann_databases.py)列出以上 alpha 数据；HUMAnN 4 为 alpha，3.9 为稳定版。EC-filtered 蛋白库不能代表完整 UniRef90。软件、库版本及 MetaPhlAn 索引的兼容性须按具体组合测试，不将两者默认视为可搭配；如需完整蛋白家族，应单独评估 [HUMAnN 3.9 数据清单](https://github.com/biobakery/humann/blob/v3.9/humann/tools/humann_databases.py)。

## 建议维护方式，待验证

- 建立只追加的版本目录，保存原始压缩包、来源 URL、获取日期、大小、上游摘要和本地 SHA-256、软件版本、依赖及许可证据；用 manifest 记录上游真实文件、分卷顺序和摘要，禁止用可变 latest 覆盖历史版。
- 收录上游原始 `mpa_latest`，连同抓取时间、内容和摘要作为快照保存。每个可安装的固定版本目录另放 `mpa_latest`，内容指向该目录实际包含并已核验的数据库索引名；例如 4.1 的文件内容为 `mpa_vJun23_CHOCOPhlAnSGB_202403` 加换行。该固定版本指针是本地生成文件，不冒充上游原件。最新可交付版本只有在对应数据库及配套文件全部取得、校验并测试后才更新指针；否则保留上次可用版本并标记上游有更新。
- 按实际代下载、网盘留存和向请求用户交付的方式核对上游数据库及网盘平台的适用条款；软件代码许可不自动覆盖数据库。这里不预设公开发布数据库，也不将代下载直接等同于再分发。
- 先试较小的 UniRef 和 mapping：源文件下载校验 → 百度上传 → 完整回读 SHA-256 → 境内客户端下载、解包及软件读取。来源未提供可信摘要时，自算哈希只能证明传输前后一致，不能独立证明源内容正确。
- 完整 ChocoPhlAn 及 4.1、4.2 的预构建索引大于目前讨论的 15 GB 单文件范围。若账号/API 不能原样上传，候选是在具备磁盘预算的节点上按固定尺寸分卷，保留原包与每卷摘要、明确重组命令并验证重组结果；分卷并不缩小总数据量，也不证明现有链路支持。可选仅提供 markers 并由用户本地构建索引，需测构建时间和资源。
- 每次准备固定版本快照，先检查上游清单变化及摘要，再增量制作新目录；旧版保留策略、网盘容量、费用、分享有效期、配额与运维频率待定。现有小文件交付证据不代表几十 GB 长期维护已验收。
- 最终要做真实的小样本端到端测试，记录软件版本、数据库组合、读取结果和必要的 DIAMOND/Bowtie2 版本；不以成功解压代替生物分析兼容性验证。

项目传输基线和已有证据见[高速传输工具调研](https://github.com/bioinfo-truth/fast-transfer/wiki/Transfer-Tools)，后续可执行传输验证沿用现有 [Issue #2](https://github.com/bioinfo-truth/fast-transfer/issues/2)、[Issue #4](https://github.com/bioinfo-truth/fast-transfer/issues/4) 与 [Issue #5](https://github.com/bioinfo-truth/fast-transfer/issues/5)。
