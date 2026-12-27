# NOTICE（定制分支修改说明）

## 上游项目

本仓库基于开源项目 [ZLMediaKit](https://github.com/ZLMediaKit/ZLMediaKit)（上游许可证：MIT，`LICENSE` 文件原样保留，上游著作权归上游项目及其贡献者所有）。上游基线：master 锁定提交 `5f11d3b3`（基线标记 `2026.06.14-5f11d3b`）。

## 本仓库修改说明

本仓库是 AirAI-Lab 维护的流媒体引擎定制分支（发布镜像）：相对上游基线的修改仅限

1. 持续集成工作流（`.github/workflows/` 共 13 个文件）：禁用上游 11 个平台 CI 工作流（文件后缀改为 `.disabled`），`docker.yml` 为唯一镜像发布工作流（发布到 GHCR），`repo-gate.yml` 为仓库门禁工作流（报告模式，不阻断合并）；
2. 仓库门禁配置（`repo-gate.config.json`，登记上游基线与各检查项豁免）；
3. 说明与变更记录文件（`README.md` 顶部「关于本仓库」节、`RELEASE-NOTES.md`、`CHANGELOG.md`、本文件）。

源码零改动；未修改上游许可证与著作权声明。

修改记录日期：2026-12-28。逐条定制提交清单见仓库变更记录与发布说明。
