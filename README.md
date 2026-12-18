# 月影缘结 V4.2.6 · 发布包合集

自制单机 Galgame《月影缘结》V4.2.6 的全部发布文件（Windows / Android / WebGL 网页版）。
剧情包含原篇 + DLC「白夜花」，2D 动态立绘 + 实时 3D 模型，存档支持电脑与手机互通。

## 下载

| 平台 | 文件 | 大小 |
|---|---|---|
| Windows | [月影缘结-V4.2.6-Windows.7z](月影缘结-V4.2.6-Windows.7z) | 61.4 MB |
| Android 64 位（绝大多数手机） | [月影缘结-V4.2.6-arm64.apk](月影缘结-V4.2.6-arm64.apk) | 67.7 MB |
| Android 32 位（老设备） | [月影缘结-V4.2.6-armv7.apk](月影缘结-V4.2.6-armv7.apk) | 75.3 MB |
| 网页版（整包） | [月影缘结-V4.2.6-Web.zip](月影缘结-V4.2.6-Web.zip) | 63.3 MB |
| 网页版（可直接托管的目录） | [GitHubPages/](GitHubPages/) | 63.4 MB |

在线试玩（GitHub Pages）：<https://ii45i454i88.github.io/tsukikage-enmusubi/>

> 网页版为 Brotli 压缩 + JS 解压兜底构建，首屏下载约 63 MB（wasm 仅 4.4 MB），任何静态托管都能直接用，无需配置 Content-Encoding。国内访问 github.io 速度较慢，建议下载本地包，
> 或解压 Web.zip 后双击「启动网页版.bat」用 http://localhost 打开（不能直接双击 index.html）。

## 运行方式

- **Windows**：解压 7z，双击 `月影缘结.exe`。
- **Android**：安装对应架构的 APK。两个包 versionCode 相同，不能同时安装，装一个即可。
  首次启动若提示「未知来源」，在系统设置里允许安装即可。
- **网页版**：解压后双击 `启动网页版.bat`（端口被占用会自动换 8081/8082/8090/8123），
  或执行 `python -m http.server 8080` 后访问 `http://localhost:8080/`。

## 存档互通

1. 在 A 设备「菜单 → 读取/保存 → 导出全部存档」；
2. Windows 存档落在 `C:\Users\<用户名>\Downloads\月影缘结存档`，
   安卓落在 `内部存储/Download/月影缘结存档`，同时各写一份 `月影缘结存档_最新.json`；
3. 拷到 B 设备的「下载」目录，打开「导入存档」，列表里会直接出现该包，点导入即可（覆盖同名槽位，建议先备份）。

网页版底栏另有「导出存档 / 导入存档」按钮，导出的 json 与 Windows、安卓完全通用。

## 校验值

```
月影缘结-V4.2.6-Windows.7z   64,422,594 字节
  ceca9736fd252e337b32e7580a000a3779cfedff8436903df01a9de44be45b4b
月影缘结-V4.2.6-armv7.apk    78,942,940 字节
  4c1037105a97686a63a3e01677c0be30ec8fd1a550c6022f42eb06d4bbd6ee6e
月影缘结-V4.2.6-arm64.apk    70,956,649 字节
  75a93625981e8ab7151c3bfee49e29b72cb430fb307f411ee132a8a7c59b690e
```

## 说明

- 引擎：Tuanjie 2022.3.62t19（Windows / Android）、Unity 2022.3.62f3c1（WebGL）。
- 3D 模型与 2D 立绘均为作者自制。
- 本仓库仅用于发布与备份，不包含工程源码。详细更新记录见 [版本说明.txt](版本说明.txt)。