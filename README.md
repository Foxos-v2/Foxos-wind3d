# Foxos-wind3d

WineD3D is the component of Wine that implements a replacement for Microsoft Direct3D.
WineD3D 是 Wine 中替代 Microsoft Direct3D 的组件。

Upstream: https://gitlab.winehq.org/wine/wine

## 预构建包

本批资料日期：2026-12-31。Release：[wined3d-packages](https://github.com/Foxos-v2/Foxos-wind3d/releases/tag/wined3d-packages)

这些是预编译输出包，不含源码、补丁或构建脚本。上传后以 Release 资产保存，不进入 Git 文件树。

目标环境：**FoxOS glibc 版**（不是 bionic）。

| 文件 | 版本 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| [wined3d-7.21.tar.gz](https://github.com/Foxos-v2/Foxos-wind3d/releases/download/wined3d-packages/wined3d-7.21.tar.gz) | 7.21 | 4,210,764 | `9da8a5ae5209ea0a3455686e78f8371a41d856186c7871cba5d676f27382feeb` |
| [wined3d-8.0.2.tar.gz](https://github.com/Foxos-v2/Foxos-wind3d/releases/download/wined3d-packages/wined3d-8.0.2.tar.gz) | 8.0.2 | 3,928,174 | `a2164f8752de1a1e73c6e64bfd7afc318069752b719c0747dc2f0a03d587a0cc` |
| [wined3d-8.20.tar.gz](https://github.com/Foxos-v2/Foxos-wind3d/releases/download/wined3d-packages/wined3d-8.20.tar.gz) | 8.20 | 4,140,620 | `a5c5e409f3f161bbbb0b17ac6b35c08312f659349528600672b052d1ad9156c7` |
| [wined3d-9.0.tar.gz](https://github.com/Foxos-v2/Foxos-wind3d/releases/download/wined3d-packages/wined3d-9.0.tar.gz) | 9.0 | 3,154,817 | `d3d8177cbaf4d754576c2b146050bae3a56bbb1d050486875559dd161c26952c` |

## 包结构

以下按包内文件集合分组；同一组内的包具有相同的目录/文件结构。表格中的 `<br>` 表示换行。

| 适用版本 | 目录与文件 |
| --- | --- |
| 7.21, 8.0.2, 8.20, 9.0 | `system32`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll`, `wined3d.dll`<br>`syswow64`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll`, `wined3d.dll` |

## 上游与后续更新

上游：https://gitlab.winehq.org/wine/wine。

上游为 Wine 的 WineD3D 组件。

本批包只有编译后的覆盖文件；后续从上游拉取最新源码自动更新时，还需要在对应上游源码基础上建立/确认构建环境、目标 ABI 和打包流程。
