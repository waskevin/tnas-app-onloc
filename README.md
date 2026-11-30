# Onloc for TerraMaster TOS

Onloc 是自托管的设备定位与远程控制服务。官方部署由 API、React UI、PostgreSQL 和 Caddy 组成；本仓库按官方 Compose 结构准备 TOS 双架构应用。

## 来源与架构

- 上游部署：https://github.com/onloc-app/onloc
- API 镜像：`ghcr.io/onloc-app/onloc-api:beta`
- UI 镜像：`ghcr.io/onloc-app/onloc-ui:beta`
- 数据库：`postgres:16-alpine`
- 入口代理：`caddy:2-alpine`
- 目标架构：`linux/amd64`、`linux/arm64`

## 访问与持久化

- TOS 宿主端口 `6144` → Caddy 容器端口 `80`。
- PostgreSQL 数据持久化到 `./data`。
- API 上传文件持久化到 `./uploads`。
- 不使用 `privileged` 或 `host` 网络；服务通过 Compose 默认网络互联。

## 官方部署一致性

Compose 中的服务、镜像、健康检查、依赖顺序、端口和数据卷均依据上游 `docker-compose.beta.yml` 整理。发布前必须在 NAS x86_64 上验证 Caddy 入口返回真实 Onloc 页面，并清理临时测试容器；不得把单独 UI 容器的响应当作完整服务证据。

## 合规与维护

- 版本更新时同步核对 API/UI 镜像的 amd64、arm64 manifest、SHA-256 和许可证。
- 默认数据库口令仅用于官方示例；生产部署应按平台能力提供用户可修改的安全配置。

## 应用简介

本文档说明本应用在 TerraMaster TOS 上的部署与使用方式；具体功能以应用本身及上游项目文档为准。

## 双架构支持

应用元数据与安装材料按 linux/amd64 和 linux/arm64（aarch64）双架构维护；部署时请使用与设备架构匹配的包。

## 配置与数据

请先查看 `docker-compose.yml` 中的环境变量、端口和卷挂载。将持久化目录放在 NAS 数据卷中，并为必填密钥设置强随机值。

## 相关链接

上游项目、许可证和维护入口以 `app-metadata.json`、`NOTICE.md` 及仓库中的链接为准。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
