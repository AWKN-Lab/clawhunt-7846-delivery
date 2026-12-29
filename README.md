# 7846 · BB-2654 海边公路挡浪墙｜斜向涌浪绕行后合拢

单镜无声，6.5 秒，24 fps，1024×640，Blender 5.0.0。交付的是可编辑工程和真实液体模拟。请先看成片，再在时间线上检查挡浪、散滴、绕流和下游扩散。

**另取[权属及跨环境复验补充包](supplement/)**：按原订单口令单独解压，不与主分卷混放。署名方已确认个人创作，无雇佣归属、共同创作者、外包或已列第三方素材以外的其他权利方。实名附件与原授权说明合并查阅。

从仓库 44 卷跨盘解出主包，975 项清单校验通过。独立配置下用 CPU 重渲第 67 帧，与交付帧相比 RGB 平均绝对差为 31.44 / 65535；7 个抽查帧的液面顶点数和粒子数与原冷开记录一致。[复验步骤和斜向流动分区读数](supplement/README.md)列有原始数据位置与适用范围。此项为同机测试，第二台物理机尚未实测。

## 取得完整文件

仓库内含[全部加密分卷](archive/)、[各卷校验值](SHA256SUMS)和[解包后的 976 个文件校验清单](UNPACKED.sha256)。本次补证保留原作品和原授权范围，解密信息仅在订单交付正文内。无需 Git LFS。

请下载本目录全部 archive/BB2654.7z.001 至 .044，保持同一目录。按 SHA256SUMS 核验（可用 sha256sum -c SHA256SUMS）。用 7-Zip 打开 .001，使用本订单交付正文中的解压信息。不要将此 44 卷方案与原 Release 三卷混放；按编号顺序拼接的密文 SHA-256 均为 e47d17c525c5b13c5b1364d958b55d2fea31779d030b7906906c8c8b478f53f0。保留解出的 BB2654_7846 全目录。

## 按原标核验

1. **题材验收**：打开 07_output/BB2654.mp4。第67帧看公路外侧挡浪墙冲高散滴；105–111帧两侧碎沫渐接，115–127帧背侧弧形汇流，135–143帧扩散。第50–59帧上游 y=-2.6m 局部平均速度偏角约13.6°，第一道浪线接近正向；流向和波前不是同一测量。
2. **本类型验收**：Manta 求解，原位完整缓存。08_preview/control.csv、shift_sections.json 和 audit_summary.json 对照撤墙和同参数父版右移1.2米：第67帧原左区峰值1.418→0.963m、新右区0.868→1.274m。高于墙顶且离面至少5cm，原位上40下153近静15粒子帧，撤墙0。见 measurement.md，三断面同时满足内向、中央顺流和抬升条件的原位20帧、撤墙0帧；非稳定身份追踪。
3. **通用验收**：下面按源工程、目录、权属、时长、客户裁定分别核对。
4. **完整可编辑工程**：打开 01_project/7846_v18b.blend，整包相对依赖，无外部插件。复制工程到同一目录，静态平移 WALL | move + rebake，20个子件随动，旧泡沫停显。旧液面不会自动更新。保留大于12 GiB空闲，确认同级 _rebuild 目标不存在，从 01_project 执行 blender -b edited.blend --python-exit-code 1 -P rebuild.py（edited.blend 指平移副本）。原件另存；重算后重审新缓存。已同机换目录冷开并复渲67帧，未在第二台物理机实测。
5. **目录与清单**：01_project 工程和重建脚本、02_assets 资源、03_cache 缓存780件、04_render/SH01 逐帧PNG16共156张、05_edit 编码命令、06_audio 无声说明、07_output 正片、08_preview 低码率小样、首中尾联系表和7张同帧核对图。无外部剪辑工程。shotlist.csv 对应1–156帧；manifest.json 列975项，连清单共976文件。按 files 中 path、bytes、sha256 核验。Cycles 24采样、AgX Medium High Contrast。
6. **权利文件**：02_assets/rights/RIGHTS.md 说明署名、AI辅助制作、无外包、按本单约定用途授权，并关联清单。BOM.md、PolyHaven-license.html 及来源记录列 Asphalt 04、CC0、制作者和使用范围。具体署名限包内查看。
7. **结算口径**：6.5 秒 × 25 元/秒，按标书计算为162.50元，不代表已结算。
8. **验收决定**：以客户看过后的答复为准。

## 独立核验步骤

在仓库根目录用 Git Bash 或 Linux shell 执行，解压时交互输入口令。请使用空的核验目录，避免混入旧缓存。

```sh
sha256sum -c SHA256SUMS
7z x archive/BB2654.7z.001 -overify
cd verify/BB2654_7846
sha256sum -c ../../UNPACKED.sha256
ffprobe -v error -count_frames -select_streams v:0 -show_entries stream=width,height,avg_frame_rate,nb_read_frames,duration 07_output/BB2654.mp4
```

本地复核结果：44 卷组成同一密文流。解包后 976 项，主片 1024×640，24/1，156 帧，6.5 秒；7 张核对图与对应 PNG16 同摘要。第 67 帧同机换目录重渲，16 位通道平均绝对差约 0.0134。跨机仍需在目标电脑上打开工程并核验依赖。

复核汇流时，取 08_preview/sections-replay.json 三个断面的 events.A.joint 帧号交集，结果为第 91 和 93–111 帧；events.B.joint 的交集为空。判据是两侧向内、中央顺流且抬升超过 0.10 m。可对照同目录 common.csv 与 plan.json。近墙浪线、薄沫间隙及粒子身份限制见 measurement.md。授权范围和第三方署名以解包后 02_assets/rights/ 内文件为准。
