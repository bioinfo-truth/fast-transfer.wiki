# bioBakery workflows 数据库清单（源码调研）

2026-11-22，范围为 [biobakery_workflows](https://github.com/biobakery/biobakery_workflows) master commit `8e6800689169863b6cc5b52c9d3188c058fffdb2` 的 Python 安装器和工作流，不代表 bioBakery 所有软件，也不保证下游工具其他版本下载相同文件。未执行安装、完整下载或验证兼容性。

## 安装器实际分支

依据 [biobakery_workflows_databases.py](https://github.com/biobakery/biobakery_workflows/blob/8e6800689169863b6cc5b52c9d3188c058fffdb2/biobakery_workflows/biobakery_workflows_databases.py)：

- `wmgx`：调用 HUMAnN 下载 full utility mapping、full ChocoPhlAn、UniRef90 diamond；KneadData 下载 human_genome Bowtie2；从已安装 MetaPhlAn 的默认目录首个 PKL 对应的 Bowtie2 索引生成 StrainPhlAn markers FASTA，并创建参考目录。安装器不负责在该步骤安装 MetaPhlAn 数据库；参考目录创建也不代表下载了参考基因组。
- `wmgx_wmtx`：以上集合外增加 KneadData human_transcriptome 和 ribosomal_RNA Bowtie2 库。
- `wmgx_demo`：同样下载 full HUMAnN utility mapping 并生成 StrainPhlAn markers；HUMAnN 使用 DEMO ChocoPhlAn 和 DEMO UniRef，KneadData 用软件附带的人源 demo 数据；并非全部都是小型 demo 数据。
- `16s_usearch`：GreenGenes 13_8 的 97% 代表序列和 taxonomy；`16s_dada2`：GreenGenes 13_8、RDP train 14、SILVA 138.1 训练集，以及 RDP 16、SILVA 138.1 species assignment；`16s_its`：UNITE 2017 压缩包。源码还对所有 `16s` 分支调用 `download_picrust_files.py`，具体获取内容由所安装 PICRUSt 版本决定，尚未锁定。PICRUSt2 ITS 工作流另外引用其 fungi 默认参考文件。
- `isolate_assembly`：调用 eggNOG-mapper 的 `download_eggnog_data.py`；确切文件与安装的 eggNOG-mapper 版本和参数有关。参考基因组用于 QUAST 时由用户选填。

这些下载子命令可能发生失败，但包装器的 `run_command` 只打印 warning 并继续，因此退出完成不能证明全部库安装成功。源码所列选项以具体执行路径为准，不以 `--available` 文字中“五种”的描述推断总数。

## 其他运行时依赖

- MetaPhlAn 标记数据库及索引、`mpa_latest` 详见 [MetaPhlAn/HUMAnN 调研](https://github.com/bioinfo-truth/fast-transfer/wiki/Metaphlan-Humann-Database-Mirror)。StrainPhlAn 所需标记由同版数据库派生；具体参考序列和使用方法按选项及版本确定。
- 可选 PanPhlAn 基因菌株分析使用特定物种的 pangenome 库，不是上述安装器自动下载的通用库。
- 独立宏基因组组装流程 README 要求 CheckM2 数据库，以及未启用 `--skip-placement` 时使用的 PhyloPhlAn `SGB.Jul20` 数据库；由各自命令另行安装。早期 isolate 流程还列有 CheckM 和其他工具数据库。见[上游 README](https://github.com/biobakery/biobakery_workflows/blob/8e6800689169863b6cc5b52c9d3188c058fffdb2/readme.md)。

## 代下载 URL 与版本约束

- KneadData 当前 master 的 [下载清单](https://github.com/biobakery/kneaddata/blob/master/kneaddata/download_db.py)：[人基因组 hg38 decoys](https://huttenhower.sph.harvard.edu/kneadData_databases/Homo_sapiens_hg38_decoys_Bowtie2_v0.1.tar.gz)、[人转录组 hg38](https://huttenhower.sph.harvard.edu/kneadData_databases/Homo_sapiens_hg38_transcriptome_Bowtie2_v0.1.tar.gz)、[SILVA 128 rRNA](https://huttenhower.sph.harvard.edu/kneadData_databases/SILVA_128_LSUParc_SSUParc_ribosomal_RNA_v0.2.tar.gz)。具体版本应以实际安装的 KneadData 为准。
- 16S、ITS 各训练集及下载 URL 直接记录在固定版本的 [config.py](https://github.com/biobakery/biobakery_workflows/blob/8e6800689169863b6cc5b52c9d3188c058fffdb2/biobakery_workflows/config.py)。旧 GreenGenes FTP 及其他来源当前可达性未测。
- 安装器写死 `uniref90_diamond` 和 demo build；HUMAnN 当前 [master 下载清单](https://github.com/biobakery/humann/blob/e07b3a34d0b94c09a8ac5d28ff95009611178be2/humann/tools/humann_databases.py)仅列 EC-filtered UniRef90，不列该 full build 或 demo 选项，直接组合可能失败；须固定版本、逐命令验证，而不能把 HUMAnN 3.9 与 4 alpha 当同一套库。
- 先按目标工作流建立单独 manifest，记录具体软件及库版本、URL、大小、校验和获取时间；非默认及可选数据库按需要交付。所有条目为待验证的代下载候选，尚无网盘交付实测。
