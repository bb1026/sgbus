# SGBus for macOS

新加坡巴士到站查询的 macOS 原生客户端（arm64，macOS 12+）。

## 版本信息

| 项目 | 内容 |
| --- | --- |
| 版本 | 1.0 |
| 架构 | Apple Silicon (arm64) |
| Bundle ID | `xyz.0515364.sgbus` |
| 体积 | 约 2.9 MB |

## 安装

1. 下载本目录下的 `SGBus-1.0-arm64.zip`（或直接使用 `SGBus.app` 目录）。
2. 解压后把 `SGBus.app` 拖进「应用程序」文件夹。
3. 首次打开请 **右键 → 打开**，因为当前版本使用开发证书签名、未做 Apple 公证，直接双击会被 Gatekeeper 拦截。
4. 若提示「无法验证开发者」，到「系统设置 → 隐私与安全性」点「仍要打开」。

## 依赖的服务

- 到站数据：`https://busapi.0515364.xyz/busarrival?BusStopCode=`
- 站点 / 线路 / 服务数据：本仓库 `json/` 目录下的 `busStops.json`、`busRoutes.json`、`busServices.json`
- 网页版：<https://sgbus.0515364.xyz>

## 说明

- 数据来源为新加坡陆路交通管理局（LTA）公开数据，本项目与其无隶属关系。
- 到站时间可能延迟或不准，请勿用于关键决策。
- 本目录仅存放编译成品；源码暂未归档，后续可迁入独立仓库并通过 GitHub Actions 自动构建。
