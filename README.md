# 谱绘 · SpectraLabel

Windows 高光谱图像标注工具。只读打开 ENVI RAW/HDR，支持矩形、多边形、手绘与逐像素标注。可选本地光谱分组，或使用已登录的 Codex CLI 提供可复核的类别建议。

## 下载

- [Windows 安装版](https://github.com/Lzy-shulab/SpectraLabel/releases/latest) 选择带有 Setup 的 EXE。
- [Windows 便携版](https://github.com/Lzy-shulab/SpectraLabel/releases/latest) 选择带有 Portable 的 EXE。

使用 Windows 10 或 11 x64，无需另装 Python 或 MATLAB。若您持有早期 1.0 本地版，请先手动下载 2.0 完成一次迁移。之后可在谱绘中直接检查更新。

## 标注

1. 拖入一对 RAW/HDR。点击已有类别改名，也可以增加类别。
2. 按 R、P 或 F 绘制区域，按 A 进行辅助标注。使用 Codex 时，会向模型发送区域合成预览、分组统计与类别说明。离线使用请选择本地光谱分组。
3. 按 Ctrl+S 保存轻量项目，保留原影像和头文件。按 Ctrl+E 选择导出路径，支持 MATLAB v7.3、HDF5、NPY、NPZ、ENVI 和多页 TIFF。
4. 将模型建议用于科研前请复核。来源图会区分未标注、人工标注、Codex 辅助和本地分组。

软件内按 F1 可查阅操作指南及组件许可。
