# Argus 安装包备份

本仓库保存 [Argus](https://github.com/Ray-lea/Argus) 官方发布的 Windows 安装包，方便日后重新下载安装。

## 文件

| 文件 | 说明 |
| --- | --- |
| `Argus_0.8.0_x64-setup.exe` | 官方 x64 安装版，10.63 MB |
| `SHA256SUMS.txt` | 官方发布页提供的 SHA256 校验值（含全部平台） |

## 校验

上传的安装包 SHA256 与官方一致：

```
3ef13de9a3832f3ce8faa6bbb064911196f18e4cdcc783640730914ed4cb6689  Argus_0.8.0_x64-setup.exe
```

Windows 上校验命令：

```powershell
Get-FileHash .\Argus_0.8.0_x64-setup.exe -Algorithm SHA256
```

## 安装记录

- 安装方式：静默安装 `Argus_0.8.0_x64-setup.exe /S`，退出码 0
- 程序目录：`C:\Program Files\Argus\argus.exe`（文件版本 0.8.0）
- 卸载程序：`C:\Program Files\Argus\uninstall.exe`
- 环境：Windows 11 IoT 企业版 LTSC，内部版本 26100，x64

## 关于 Argus

- 简介：面向 Windows 的现代任务管理器，Rust 编写，界面由 Direct3D 11 绘制
- 上游仓库：<https://github.com/Ray-lea/Argus>
- 官网：<https://argustask.com/>
- 许可证：AGPL-3.0
- 系统要求：Windows 10 22H2（19045）及以上，支持 x64 / ARM64

## 说明

- 安装包为上游官方 Release 原始文件，未经任何修改，版权归 Argus contributors 所有，遵循 AGPL-3.0。
- 安装包未做数字签名（上游 Tauri 打包现状），Windows SmartScreen 可能提示"未知发布者"，属正常现象，请以 SHA256 校验为准。