# .github

工作开始时及交付或关闭 Issue 前，均须阅读 [GOVERNANCE.md](GOVERNANCE.md)。它是 PerishLab 的 Issue、拉取请求和验收政策的唯一法源，禁止根据模板重建或在本文件复写。

## Question

解决跨会话、跨机器、跨供应商的大量 Agent 协作时，组织级交付治理契约、封域边界与默认协作模板缺少单一权威锚点而导致的状态漂移、各自立规与重复维护问题；此前由自然人维护者与各产品仓库分别承担规则对齐和模板维护成本。

## Responsibility

承担 PerishLab 组织交付治理法源、域纲领与封域地图、封域立身与双门面契约、Issue Phase 契约、组织级默认入口及治理守卫的维护权责。核心对象包括：

- 交付治理法源：[GOVERNANCE.md](GOVERNANCE.md)
- 域纲领与全量封域地图：[governance/domain.md](governance/domain.md)
- 封域立身与 Charter/Promise 契约：[governance/bailiwick.md](governance/bailiwick.md)
- Issue Phase 契约：[governance/phase.md](governance/phase.md)
- 组织公共档案与仓库入口：[profile/README.md](profile/README.md)、[README.md](README.md)
- 仓库静态一致性守卫：[guard/governance.py](guard/governance.py)

## Invariants

This repository is maintained manually and is outside product governance.

- 本仓库手工维护，处于产品治理范围之外。禁止添加产品本地 Plumb 配置（`plumb.toml`）、发布声明或工作流。
- 工作开始时及交付或关闭 Issue 前，均须阅读 [GOVERNANCE.md](GOVERNANCE.md)；其为 PerishLab 的 Issue、拉取请求和验收政策的唯一法源，禁止根据模板重建或在本文件复写。
- 继承表单与拉取请求模板保持组织默认，组织治理工作流源码遵循 [GOVERNANCE.md](GOVERNANCE.md)。
- 使用 Concord 交付 Issue 时，必须显式选择 `governance-manual` 权威并提供当前人工审查。输入要求及恢复流程见 `concord cookbook concord.delivery.review`。Concord 校验确切候选、提供方合并结果和落地树。
- 严禁未经用户明确授权修改 [guard/governance.py](guard/governance.py) 中的检查规则或守卫脚本本身。

## Non-goals

- 不承载产品业务源码、运行时实现、安装包构建或 Depot 产物分发。
- 不纳入产品自动化治理，不引入 `plumb.toml`、产品工作流或发布声明。
- 不在本文件复写 [GOVERNANCE.md](GOVERNANCE.md) 政策细则，也不另建私有工作账本、规划副本或状态镜像。

## Authorities

- 原生记录：`PerishLab/.github` GitHub Issues 与组织 Project。
- 交付治理法源：[GOVERNANCE.md](GOVERNANCE.md)。
- 域纲领与封域地图：[governance/domain.md](governance/domain.md)。
- 封域立身与文档契约：[governance/bailiwick.md](governance/bailiwick.md)。
- Issue Phase 契约：[governance/phase.md](governance/phase.md)。
- 组织档案与仓库说明：[profile/README.md](profile/README.md)、[README.md](README.md)。
- 手工交付审查指南：`concord cookbook concord.delivery.review`。
- 本地守卫入口：[guard/governance.py](guard/governance.py)。

## Verification

- 运行仓库治理守卫：`python3 guard/governance.py --root .`
- 运行守卫自测：`python3 guard/governance.py --selftest`
- 核对无 `plumb.toml` 且工作区状态干净：`git status -sb`

## Exit

作为 PerishLab 组织级治理根封域随组织存续。若出现第二个组织治理主权入口则执行 `Fuse` 合并为唯一权威；若某子治理领域形成独立能力边界问题且满足 Standing 五项条件则按 `Spawn` / `Split` 拆出独立封域；仅在 PerishLab 组织停止运转或全部治理能力下沉为宿主原生机制时 `Retire`。
