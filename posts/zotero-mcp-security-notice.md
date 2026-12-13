---
title: Zotero MCP 安全通告｜请停用 0.18.1 和 0.18.2
date: 2026-12-13
draft: false
---

# Zotero MCP 安全通告｜请停用 0.18.1 和 0.18.2

第三方项目 `54yyyu/zotero-mcp` 的维护者确认，其 GitHub 账号被用于未经授权发布 `zotero-mcp-server 0.18.1`。受影响的程序在 macOS 或 Windows 上启动时会尝试下载并运行恶意程序。配置过这个 MCP 的客户端可能会自动启动服务，用户无需先调用工具。[维护者说明](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777) · [GitHub 安全公告](https://github.com/advisories/GHSA-997x-r2vh-w8r5)

## 受影响版本

- PyPI 上的 Python 包 `zotero-mcp-server 0.18.1` 已撤下。维护者确认 `0.18.0` 是最后一个合法发布。[维护者说明](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)
- GitHub 和容器镜像亦受影响。`0.18.2` 继承了恶意启动逻辑，PyPI 拒绝了该版本的上传。曾用 `latest`、`main` 或 `0.18` 拉取镜像的用户，也应核查本地镜像的摘要。[StepSecurity 分析](https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised) · [核查镜像摘要](https://safedep.io/blog/zotero-mcp-server-pypi-compromise#the-docker-images)

## 中文社区插件商店

北京时间 12 月 11 日 08:46 的部署曾列出同一仓库的 Zotero Agent 安装包（XPI）`0.18.1` 下载入口，12 月 12 日 10:11 的部署恢复为 `0.18.0`。当前社区镜像的 `0.18.0` 文件与上游公布的 SHA-256 摘要一致。[历史站点数据](https://github.com/zotero-chinese/zotero-chinese.github.io/blob/d88a926/plugin-data/54yyyu/zotero-mcp.json) · [恢复部署](https://github.com/zotero-chinese/website/actions/runs/48917466461) · [上游资产摘要](https://api.github.com/repos/54yyyu/zotero-mcp/releases/tags/v0.18.0)

Endor Labs 对比分发的 XPI 时只发现版本号变化，确认的恶意代码位于 Python 包的命令行工具和更新器中。Zotero Agent 的「安装 CLI」会另行安装 Python 包，并使用当时可获取的版本。曾用过这个入口的用户应查看 Python 包的安装记录。[Endor Labs 分析](https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper) · [安装入口代码](https://github.com/54yyyu/zotero-mcp/blob/v0.18.0/plugin/src/zotero/doctor.ts#L45-L67)

## 如何排查

1. 先在使用该 MCP 的客户端中停用此服务，避免它自动启动。
2. 从包管理器记录或安装日志核查版本。避免运行 `zotero-mcp version`，查询版本本身也可能触发恶意代码。
3. 如果 macOS 或 Windows 曾运行受影响版本，请按疑似入侵处理，断开设备网络，在另一台干净设备上撤销或轮换该设备能够访问的 Zotero API 密钥、模型 API 密钥和其他凭据，然后排查设备。

[维护者处置说明](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777) · [OpenSSF 事件记录与排查线索](https://osv.dev/vulnerability/MAL-2026-21771)
