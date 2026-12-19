# 谱绘 · SpectraLabel 2.5.0

Windows 高光谱影像标注与分析工具。打开影像和已有 GT，逐波段检查读数，校正黑白板，在画布上补充标注，再对照参考光谱并导出科研报告。上述流程可在本机离线完成。

**[下载安装版 Setup](https://github.com/Lzy-shulab/SpectraLabel/releases/download/v2.5.0/SpectraLabel-2.5.0-Setup.exe)**　·　**[下载便携版 Portable](https://github.com/Lzy-shulab/SpectraLabel/releases/download/v2.5.0/SpectraLabel-2.5.0-Portable.exe)**　·　[版本说明](https://github.com/Lzy-shulab/SpectraLabel/releases/tag/v2.5.0)　·　[界面图解](docs/2.5/README.md)

适用于 Windows 10 / 11 x64，无需另装 Python 或 MATLAB。日常使用可选安装版，临时试用可直接运行便携版。两个 EXE 均未做 Windows 代码签名。

[![谱绘 2.5 标注工作区。河谷模拟影像上有耕地、水体和建筑三个区域，右侧为标注列表和当前像素的光谱](docs/2.5/main.png)](docs/2.5/README.md)

## 第一次使用

打开起始页的 **矿物校正示例**，用 201 个波段、两块模拟参考板和三个已标区域走一遍分析流程。想先练习绘图，可点右侧的「打开示例」进入河谷农田。

| 想做什么 | 操作 |
| --- | --- |
| 导入影像和 GT | 拖入 ENVI 影像或 HDR 中任一文件，也可打开 MAT、HDF5、NPY、NPZ、TIFF。单独的 GT 请用与影像同尺寸的二维编号图 |
| 检查数据质量 | 按 **Ctrl+Shift+Q**，核对实际量程，筛选坏波段、缺测、恒定和上限命中，查看异常位置 |
| 校正黑白板 | 「分析 → 黑白板校正」支持逐列均值、整板均值和逐像素校正。结果和当前标注另存为 HDF5，保留原图 |
| 查看每个波段 | 选「逐波段」看单波段灰度图。**Alt + 单击**锁定像素，按 **I** 查看每个波段的波长、读数和状态，支持 CSV |
| 手工标注和补样 | 按 **R / P / F** 绘制矩形、多边形或手绘轮廓。按 **Q** 推荐最多 12 处未标注位置，选类确认后只写入一个点 |
| 比对参考谱 | 选中区域或锁定像素，在「分析」中检索 USGS、同图人工与 GT 样本，或导入自己的 CSV 参考库 |
| 保存与交付 | **Ctrl+S** 保存项目及匹配记录，**Ctrl+E** 导出数据集，**Ctrl+Shift+R** 生成带结论与图表的 PDF 或离线 HTML |

轻量项目 `.slproj` 引用原始影像。移动或分享时请保留配套数据。要打包影像和标注，可导出 MATLAB v7.3、HDF5、NPZ、NPY、ENVI 或多页 TIFF。按 **F1** 查看完整说明。

## 界面预览

| 黑白参考与校正参数 | 逐波段质检与异常定位 |
| --- | --- |
| [![参考板响应曲线与逐列均值设置](docs/2.5/calibration.png)](docs/2.5/calibration.png) | [![校正后筛选出的四个待查波段](docs/2.5/quality-filter.png)](docs/2.5/quality-filter.png) |
| **USGS 参考谱对照** | **科研报告分页预览** |
| [![查询区域与高岭石参考曲线的比较](docs/2.5/matching.png)](docs/2.5/matching.png) | [![模拟矿物样本校正与匹配报告](docs/2.5/report.png)](docs/2.5/report.png) |

[查看起始页、逐波段读数、补标推荐和导出等完整界面](docs/2.5/README.md)。截图均使用内置模拟数据。

## 光谱匹配与辅助标注

- 内置 [USGS Spectral Library Version 7](https://doi.org/10.5066/F7RR1WDJ) 的 splib07a 原始 ASCII 光谱库。可离线检索 2,456 条反射相关记录，默认显示 1,781 条 AREF。外部光谱匹配需要实际波长与单位。光谱角越小，谱形越接近。排名无法直接给出物质存在概率、元素组成或含量。
- 有至少两类人工或 GT 样本时，可在「分析 → GT 监督分类」比较光谱角映射、最近质心、高斯朴素贝叶斯与收缩线性判别结果，并查看同图空间验证。先复核再采纳，新候选只填充空白。
- 按 **A** 可选择本地光谱分组，或使用已登录的 Codex CLI。仅在选择 Codex 并生成建议时，程序才会向模型发送选区合成预览、分组信息、光谱摘要、类别名和说明，并使用本机账户额度。离线分析和报告生成无需 Codex。

## 从旧版升级

**2.x 用户**可在工作区右上角「… → 检查 GitHub 更新」获取 2.5.0。启用自动检查后，程序也会在启动后和运行期间定期查询。安装版获取 Setup，便携版获取 Portable。升级前请保存项目并保留影像，安装时先关闭旧程序。

早期本地版 **1.0** 使用旧更新地址，请从本页手动下载一次 2.5.0，之后即可从谱绘独立仓库检查更新。遇到网络限制时，也可直接打开[最新正式版](https://github.com/Lzy-shulab/SpectraLabel/releases/latest)。只需下载对应的 EXE，`spectralabel.json` 由程序读取。

本仓库提供 Windows 成品和使用说明。GitHub 自动生成的 Source code 压缩包只包含仓库中的文档与截图。
