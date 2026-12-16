<a id="delivery-governance"></a>

# 交付治理

PerishLab 以 Issue 为有界工作的持久账本，以 Project 为规划权威，以拉取请求为一个有界工作单元的交付投影。Issue 记载问题、结果、验收、Non-goals、决策、进展、关系及完成状态。拉取请求记载确切变更和验证。产品源码与发布记录各自证明实际行为与分发。Project 按下述过渡规则管理候选归属、优先级、周期、周期分配、周期内顺序、规划决策及周期复盘。

Concord 提供原生 Project 规划及以 Issue 为锚的执行控制面，协调本地 Member、Claim、Boundary、私有 Artifact、会话活动、非独占占用及确切交付准备。GitHub 保有 Issue 和 Project 的原生事实。Concord 可投影有界的当前事实，禁止另存规划或工作账本。

<a id="issues"></a>

## Issue

每个 Issue 指定一个可观察结果，并选用匹配的组织 Issue 类型。

- **Feature** 请求新增或改变产品行为。
- **Bug** 描述违反现有契约的行为。
- **Task** 交付有界的运维或维护结果，禁止借此增加产品行为。
- **Auto** 记录自动化端到端完成的一项已注册确定性仓库内容维护。人工变更禁止使用 Auto，契约见下文。

Issue 须写明结果、验收条件和 Non-goals。Feature 还须说明所解决的问题。Bug 须写明实测行为与预期结果。Task 须明确精确范围。

Bug 须区分直接观察、推断成因和未决诊断，指明既有契约及确切的消费者或执行上下文。推断必须经复现或验证，方可纳入修复范围。

验收须列出关闭 Issue 所需的全部条件，包括仅在合并或 stable 分发后才能获得的证据。拉取请求合并只证明其证据覆盖的条件，其余条件仍须满足。

影响有界结果的决策和进展须记入 Issue 正文或时间线。相邻工作另建 Issue 或子 Issue，禁止增入私有账本。长期产品规则归经裁决的源码或组织政策，并保留起源 Issue 和拉取请求的谱系。

Issue 的默认粒度是顶层 Agent 约一周以内能交付并验收的一项完整任务。此尺度仅用于划分范围。先选最小可用结果，随信息增补拆分、为更大目标建立 Project、收窄或停止。保留原始研究、承诺和明确处置，禁止悄然扩大单个 Issue。

大结果使用父 Issue 和子 Issue。各交付叶节点须可独立关闭。确切顺序和阻塞使用 GitHub 原生 Issue 依赖，禁止用标签代替关系。

关闭 Issue 前须逐项结清验收复选框。超出合并拉取请求的验收，须等待权威证据并以最终评论记录，期间 Issue 保持开启。禁止为后来协议改写已关闭的历史 Issue。

### Issue Phase

Phase 描述 Issue 剩余工作的类别。读取或更新原生字段遵循 [Issue Phase 契约](governance/phase.md)。

<a id="project-planning"></a>

## Project 规划

Project 是独立受托的规划范围，可承载月级或更长期的目标、有界阶段或基础设施与维护等持续运营领域。时间尺度用于指导粒度，无需日、周、月层级或自动升级。有界目标明确完成与退出条件，持续运营领域通过显式阶段目标复盘服务结果、风险和维护负担。

首阶段以私有组织 Project #1 为全域唯一规划权威。保留其切换、C1/C2 决策和真实 C1 复盘。后续显式受托的 Project 可以各自承载长期目标并共享原始 Issue。仅有成员关系不授予竞争性的规划权、资源分配权或执行权。各 Project 须在原生 README 与更新中记录目标、投入边界和实际委托。提供方凭据的权限不构成这些委托。

<a id="goals-contributions-and-shared-work"></a>

### 目标、贡献与共享工作

各 Project 将目标结果和当前证据与核心缺口、阶段成果和近期选定 Issue 关联。缺口尚无 Issue 时须显式记录。一项共享 Issue 可对多个 Project 作出不同贡献，由局部贡献字段与阶段字段描述。Issue 类型、Phase、范围、依赖和验收仍只有一份原生事实，禁止用 Project 局部值镜像或重定义。

局部优先级、周期及顺序可有差异。当共享工作造成范围、资源或交付预期不相容时，受托规划者须在约定边界内记录一个有依据的处理决定，超界选择交还用户。禁止假定全局排序、优先级同步、自动结转或跨 Project 事务。按稳定 Issue 身份对共享工作去重，各 Project 分别评估受益。

基础设施交付确立证据所证明的能力，采用它的各 Project 须另行验证所承诺的采用和结果。复盘分别核对实际缺口缩减、源码完成、发布、安装及最终运营或用户结果。决策及复盘须引用 Issue 和原生规划证据。Issue 数量、委托成功和 Agent 活动本身不足以证明用户收益，还须计入复核、重启、纠偏和管理成本。

覆盖报告须列明仓库与 Project 范围、观察区间、分页及未知项。候选池未收录某 Issue 只是一项观察。当前无周期、无合格候选、规划不可读是不同结果，均不足以判定全域无工作。入口文字陈旧时，依据当前原生事实作显式审查变更并保留历史。单一快照不足以建立进展趋势。

在扩展功能随包含它的 stable 发布、完成实际安装消费并通过鉴定前，既有单 Project 操作仍是支持的写入边界。超出 Concord 已鉴定能力的操作可使用 gh 或原生网页，须有显式意图并回读。禁止以此重放结果未知的 Concord 写入，或绕过身份、新鲜度、权限拒绝。gh 保留凭据与提供方传输的独立职责。

用户设定目标和投入边界。受托规划 Agent 可在界内维护候选、优先级、周期分配和顺序，无需逐项请示。改变目标或超出委托边界须交还决策。提供方 token 仅表明可用 API 权限。写入前核实实际 Project 与每个受影响对象，仅名称相同或列入 Project 不授予对无关对象的权威。

Project 规划与产品执行相互独立。入选、优先级和周期归属既不授权源码或提供方操作，也不结清技术前置条件、质量检查或验收。Issue 所有者维护原生父子与 blocked-by 关系，Project 消费这些事实。调整视图顺序不改变依赖。

<a id="planning-truth"></a>

### 规划事实

正式规划以 Project 自有字段和原生条目顺序为准。

- 优先级是 Project 局部的 Urgent、High、Medium 或 Low，仅表达相对重要性。进展、执行就绪和权限各有其独立依据。
- 原生 Iteration 确定周期及其确切区间。周期分配只表达规划选择，不设 Issue 截止日期或声称完成。
- 原生条目顺序表达周期内的具体次序。优先级、周期分配和顺序各自独立，供视图读取。

显式保留尚未审定的优先级和未分配的周期。加入候选不构成工作承诺，无需编造估算或日期。声称覆盖前，须盘点当前全域仓库及全部开启的普通 Issue。仓库不可读、提供方故障和截断读取均为覆盖未知。保留既有试点历史，禁止批量补录已关闭 Issue。Auto Issue 单独作为只读观察展示，不进入普通优先级或周期修改。

Project 原生描述与更新保留规划决策、调整原因和周期复盘。Issue 正文与时间线保留本工作范围内的决策、技术关系、进展和验收。交付或评审规划能力的 Issue 不另设候选表或周期账本。Concord 本地不存规划副本。人工 GitHub 编辑仍是原生事实，Concord 根据早先观察写入前必须重读。

<a id="cold-start-and-cutover"></a>

### 冷启动与切换

用既有 Issue 执行和交付机制启动 Concord 的 Project 能力。源码交付、包含变更且完成分发的 stable、实际安装后的能力各需单独取证。文档或源码合并不激活正式规划权威。

安装包含该能力的 stable Concord 后，鉴定并迁移既有 Project #1。绑定身份、私有可见性、字段归属、当前值、候选、视图及自动行为，保留实际历史及他人变更。试点所附组织 Issue Priority 和混合 Planning 字段仅为启动输入。须在 Project 中记录确切切换和独立原生回读。

切换后，Project 局部优先级、原生周期与条目顺序是唯一规划事实。停止为规划读写旧 Issue Priority，禁止从 Project 回写同步。只清除能证明未被他人改动、由试点写入的确切旧值，保留谱系和组织字段本身。外来或未知变更须显式处置，禁止盲清。禁止将旧报告的优先级或 Next 选择导入为已批准承诺。

Project 自动行为须按此范围显式鉴定。禁止静默关闭 Issue、引入未选择的后代、把合并标作验收或扩大候选选择。纯远端 Project 操作无需产品 Member、工作树或健康的无关 Integration，也不得修复或绕过 Issue 执行状态。

<a id="first-cycle-and-review"></a>

### 首周期与复盘

首个正式周期按 Asia/Shanghai 的实际激活日期开始，持续七个日历日。在切换时记入原生 Iteration 身份、确切起止日及实际激活时间，禁止提前编造日期。首周期审视全域候选、明确取舍、选出少量当前投入并按实际事实调整。

受托 Agent 在约定边界内维护 Project。另一执行上下文须能仅用 GitHub 重建并消费当前选择及理由，无需私有规划清单或额外产品权限。实际区间结束后复盘，记录选择、观察到的效果、局限、剩余工作与下周期明确决定。禁止以自动结转或提前复盘代替真实首周期。

完成鉴定迁移、激活和一次真实规划调整后，产品能力可结清自身发布和安装验收。独立的周期复盘 Task 和全域里程碑须等待真实周期结束及各自详细审查条件结清。入选的产品 Issue 保有各自义务，周期结束不会关闭它们。

<a id="issue-quality-checks"></a>

## Issue 质量检查

质量检查未通过时，Issue 使用 `needs:` 命名空间下对应的 `needs:<check>` 标签。任一此类标签存在时，禁止执行该 Issue。Concord 拒绝启动 Member 或交付并指出标签。只有解决检查项并移除标签才能恢复，标签记录发现，移除是对发现已解决的显式确认。只认所操作 Issue 自身的标签，父 Issue 和其他命名空间的标签不产生该效果。

Concord 只识别标签契约，检查项、施加时间及责任方由本政策规定。检查项为闭集。

- `needs:revalidation` 在 Member 已存在 7 天且工作尚未落地时适用。重新确认结果仍有需要且范围恰当，再移除标签。续期截至 Member 启动后第 14 天。超过 14 天须关闭 Issue，由重写正文的新 Issue 取代，或放弃工作。两种情况均须删除原分支。

组织巡检负责施加标签，其设计另定。人工可施加或解决任一检查项，效果相同。

Auto 正文采用下述格式，无需人工 Issue 表单或 Concord 验收声明。Auto 没有 Member，因此不适用按 Member 年龄计算的 `needs:revalidation`。其自身的 `needs:` 标签仍拦截执行及交付，须先解决发现再移除标签，自动化不得清标签继续运行。

<a id="automated-maintenance"></a>

## 自动维护

Auto 按注册运行确定性操作，无需逐步审批，无变化时不建 Issue 或拉取请求，中断后复用已有 Issue、拉取请求和进展状态。尽力处理只限注册操作和路径。瞬时可恢复故障只在有限次数与时限内重试。遇权限拒绝、Guard 失败、范围外变更或必须人工判断时立即停止。禁止绕过门禁、扩大范围或无限重试。

Auto 仅用于仓库内容维护。发布、ruleset 和组织设置涉及外部副作用，仍由人工通过普通 Issue 处理。人工可诊断或修复阻塞后重跑。业务源码修复必须通过普通 Issue，禁止混入 Auto。

每个操作须在此注册名称、允许路径及已发布命令。首个注册项如下。

| 操作 | 允许路径 | 已发布命令 | 结果 |
| --- | --- | --- | --- |
| `follow` | 仓库根级或包中的依赖清单（`Cargo.toml`、`package.json`）和锁文件（`Cargo.lock`、`pnpm-lock.yaml`）；仅为下述机械身份迁移可改根级 `plumb.toml` | `plumb follow` | 将 `perish` registry 的 crate 和 `@perishlab` npm 包的依赖要求改为 `0`，解析到各自的最新 stable。 |

Follow 还可将根级 `plumb.toml` 中原有的 `[release] product` 移至 `[identity] ns`。已有 `ns` 时值必须相同。保留产品值及全部无关配置。遇身份冲突、其他配置修改或业务源码变更须拒绝。机械迁移纳入已注册候选并通过普通必需的组织 Guard。

`plumb lift` 在 `follow` 内执行确定性仓库编辑。第三方依赖仍遵循 Plumb 锁文件规范，禁止借本注册升级无关依赖或修复源码。

Auto Issue 正文含以下字段。

- **Operation** 为已注册名称，初始为 `follow`。
- **Target** 为维护的确切仓库。
- **Change** 写所需结果及允许路径，关联拉取请求反映实际有界变更。
- **Acceptance** 记录有界变更通过必需的组织 Guard 并合并，以及合并提交和成功的 Guard 运行。若已有失败的预检按下述条件结清为 no-op，则显式记录当前 main、最新 stable 解析结果及无交付变更。
- **Non-goals** 排除注册外变更，包括业务源码修复、第三方升级、发布及组织设置。

Plumb 负责查找或创建 Auto Issue，在 `auto/<number>` 上应用操作、验证、落地并回读合并、恢复及关闭。重跑只完成剩余工作，禁止重复建 Issue 或拉取请求。每项 Auto 变更均须通过必需的组织 Guard。拉取请求须使用非关闭引用，以便 Plumb 在关闭前记录回读的合并提交及对应 Guard 运行。最终评论结清正文验收条件并链接证据。Auto 遵循本操作契约，禁用 Concord 的验收标签、声明和人工结案流程。

首次 no-op 不创建 Issue 或拉取请求。曾失败的 Auto 可按有资格的 no-op 结清，条件是重新解析最新 stable，相对于未变的当前 main 无注册范围内变更，且没有关联拉取请求。保留的 Auto ref 必须有经写方核实的发布意图，证明相对原始基线为空。仅按确切身份注销此自有空 ref，关闭前回读其已不存在。未知、外来、非空、未合并或已并发移动的进展均须拒绝。结清记录仓库、当前 main、确切解析结果和 ref 回读，并明示未产生依赖变更、拉取请求、合并或 Guard。禁止编造交付证据或免除真实变更的必需 Guard。Plumb 独占此结清及活动 Auto 正文验收字段的迁移，操作员不得编辑或关闭它来结清。

失败时保持 Issue 开启，保留已有拉取请求并记录停止步骤及具体阻塞。未能创建拉取请求时据实记录。开启的 Issue 即为人工介入信号，恢复无需定时兜底。

受管仓库 `main` 移动时，Wharf 以 GitHub App 身份触发已发布操作，使其拉取请求能触发 Guard。Auto 合并可触发再次运行，仓库已是最新时结果为 no-op。禁止设定时兜底或 RC 门禁。App 注册与安装由人工处理，处于 Auto 范围之外。

Concord 将 Auto Issue 连同操作及状态展示为自动化持有的只读对象，拒绝附加及创建 Member。Auto 分支和拉取请求不构成无关 Member 的占用冲突或审计故障。重叠的人工 Claim 仍作为非独占观察可见。

<a id="declared-acceptance-and-comment-closure"></a>

## 验收声明与评论结案

本节适用于普通 Issue。Auto 按上文注册操作与证据结案契约执行。

首批验收目标为 `acceptance:source` 和 `acceptance:release`。恢复工作时按下文纳管的 Issue 有且仅有一个此类标签，未纳管的 Issue 不设该标签。标签只声明承诺的终点，完成后保留。进展、就绪、身份和权限仍各有其独立依据。层级和阻塞仍归原生关系，此阶段不引入消费者或部署目标。

- **source** 承诺仓库结果，即有界变更已合并，适用的检查、文档及其他源码验收已结清。消费者安装后的能力须另行证明。
- **release** 还须有包含该变更的确切 stable marker，且 Wharf 分发记录完整。记录此 marker 如何包含变更。若验收指定已安装的消费者，须辨明其产物与版本，并在那里直接验证承诺行为。更新的版本号或发布 URL 单独不足以证明包含关系或可用性。

Issue 的详细验收条件仍须逐项满足。在既有 Outcome、Scope、Acceptance 或 Evidence 字段写清消费终点、必需证据及合并后尚存义务。例如，新 CLI 命令可在当前 stable tag 后才合并，源码交付已成立而已安装 stable 尚无此命令。诊断管理工具故障前，先验证发布祖先关系及 help 或实际行为。

按 Issue 自己承诺的仓库结果择定目标。原生 release 验收读取该 Issue 所在仓库的发布权威及该权威下一次确切 stable 分发。父 Issue 不继承子 Issue 的发布权威，汇集多个产品 marker 或分发 URL 不能证明 release。本仓库承载全域 Charter，跨产品父 Issue 在此记录其协调结果。

| Issue 结果 | 目标和证据 |
| --- | --- |
| 产品源码变更 | `source`，包含适用检查、源码交付及文档。 |
| 承诺在 stable 或已安装消费者上具备的产品能力 | `release`，包含自身确切的包含性 stable、完整分发、经审查的包含关系及所承诺的消费者验证。 |
| 无产品发布仓库的研究或维护 | `source`，提供 Issue 承诺的有界结果与详细证据。禁止仅为关闭 Issue 而添加产品发布。 |
| 协调多个产品的父 Issue | 协调结果选 `source`，各必需叶节点的源码、发布及消费义务分别审查并记录。 |

source 父 Issue 仍须满足每项详细承诺。禁止用 source 标签、合并或一组 URL 代替未完成叶节点的 stable 或安装验证。最终人工审查须逐一列出必需叶节点及其确切验收证据。必需交付物保持原生子 Issue，且须先于父 Issue 结清。超出父 Issue 承诺范围的独立后续研究或实现另设开启的 Issue 及公开引用。关系纠正须在时间线说明，禁止删掉必需工作来通过结案。

将引入发布权威的产品可在源码变更落地前声明 `release`，保留权威和分发为剩余义务。当前缺失不足以证明承诺不可达，提供方不可读为未知。无产品发布的仓库（如本治理仓库）选择有界源码结果。目标选错须显式修订，保留仍需满足的源码、stable 和消费者承诺，并使旧结案失效。这些用法不新增目标或自动生命周期，叶节点仍须提供其自身发布证据。

Concord 是此标签族及声明的运行写入方。权限加固另行治理。标签历史可观察，但不足以证明有效声明或结案。保留无关标签。仅在实际恢复工作时纳管既有 Issue，禁止批量贴签或重写已关闭历史。

声明、修订和结案裁决归 GitHub Issue 评论。复用 Concord 既有自动会话关联，其执行字段仅是环境观察，不能验证身份或授权。禁止另建验收账本。Concord 实现拥有确切的版本化 marker 语法，须标明评论用途、目标、声明引用、裁决、证据引用，并以正文解释结果。声明以提供方评论身份标识自身，修订和结案评论须指向所评估的声明。

人工结案流程如下。

1. 通过 Concord 声明目标及具体承诺，保留唯一当前声明和匹配标签。
2. 随证据取得记录进展。合并、标签或绿灯只证明各自覆盖的事实。
3. 承诺变化须显式修订，引用前一声明并解释原因。新声明取代旧声明，使针对旧声明的结案失效。重开验收或实质扩围须重新审查，即使标签未变。
4. 审查每项当前验收条件。发布结案裁决，引用当前声明和确切的源码、发布、消费者证据，记明剩余条件与验证强度。此阶段接受明确标识的人工审查，禁止冒称自动证明。
5. 仅在每项条件都已结清且已有当前有效的成功结案评论时，才可手工关闭 Issue。未满足或未知时保持开启。本阶段不支持自动关闭或重开。

标签和评论写入不构成提供方事务。一项成功、另一项失败时，先检查实际时间线、标签和评论身份，再补做或纠正。严禁盲目重放。目标冲突、声明或结案缺失或过时、marker 版本不受支持、提供方故障或读取截断均无法成功结案。分别报告未满足与未知的事实。

<a id="concord-execution"></a>

## Concord 执行

普通工作从已有类型的 Issue 开始。Concord 可将本地执行附加到其稳定提供方身份，但禁止在附加对象引入 Goal、Focus、Next、Question、Addition、Phase、依赖、活动或退役状态，或复制平台时间线。

可观察或显式更新已核实的 GitHub 原生 [Issue Phase 字段](governance/phase.md)，其事实仍只存在于原生权威。

Issue 与拉取请求的观察是外部事实，禁止据此静默授权、释放或移除本地执行资源。提供方不可用记为未知。

<a id="pull-requests"></a>

## 拉取请求

拉取请求交付一个叶节点 Issue，默认使用原生非关闭引用。正文须写实际结果、有界变更、已执行验证及证据所证明的写入边界。只有每项 Issue 验收条件在合并时均可判定且为真，才可用原生关闭引用。仍须分别满足 Concord Member、Claim、Boundary、Git 和仓库特定的落地取证要求。

同一 Issue 可有多个拉取请求，各自限定在该 Issue 内。合并只证明源码交付，依赖发布的验收须另行结清。

对已纳管的验收，使用关闭引用还须已有针对当前声明的成功结案。release 验收尚未结清时，普通 Refs 拉取请求仍可合并，已安装能力须另行取证。拉取请求引用或 Issue 标签、正文、声明或结案一经变更，先前的成功检查失效，须重评当前事实。只读 CI 检查只消费 GitHub 事实，无需 Concord 本地执行状态或会话上下文。应先以观察模式引入，再按下文 canary 规则将范围明确的关闭引用检查设为必需。

<a id="product-guidance-authorities"></a>

## 产品指引权威

由 marker 绑定的 product Skill 以 `release.skill = true` 声明。其新 Depot generation 必须恰有一个名为 `SKILL.md` 的普通文件，大小不超过 3072 B。安装后的受管席位恰含该文件和安装器管理的 `metadata.json`。两种形态均禁止其他内容。历史 Depot generation 保持不可变。交存新 generation 时须满足单文件契约，升级时清除旧受管 generation 遗留的伴随文件。

`SKILL.md` 是产品的持久入口，须指向产品的权责、核心对象和不变量，给出最小常规流程，并指向后续行动所需的权威。禁止复写命令或参数清单、组织政策、架构参考、动态版本或状态、故障场景大全。受管 product Skill 禁止附带 `PATHS.md`、`SCENARIOS.md`、references 目录或同类内容。

Authority is divided as follows:

- 产品 CLI 的帮助（`--help`）定义当前命令与参数语法。
- 以代码寻址的恢复手册（Cookbook）定义复杂故障的有界恢复。
- 仓库章程（repository `AGENTS.md`）定义仓库特定的交付约束。
- 由 marker 绑定的产品技能（product Skill）承载持久入口和面向用户的 Promise。
- 本仓库拥有组织政策（organization-wide policy）。
- 经裁决的产品源码（judged product source）定义架构。复杂语言、协议或设计系统的补充规格仅可按 [封域文档白名单](governance/bailiwick.md#unstructured-documents) 放在由 `AGENTS.md` 的 `## Authorities` 显式指认的根级唯一 `DESIGN.md`，禁止写路线图或复述 Charter。
- 错误、状态及审计输出（errors, status, and audit output）是当前运行证据的权威。

复杂恢复使用共享的 `plumb::cookbook::{Code, Entry, Cookbook}` 契约。每条引用必须指向一个确切可解析的代码。确定性的 Human 与 JSON 展示传达等价条目内容。简单错误须自足，禁止发出 Cookbook 引用。确无复杂恢复的产品不得暴露空 Cookbook 命令或占位条目。

应用、插件、模板或领域知识等未绑定产品 marker 的 Skill，由各自所属系统定义形态和生命周期。

<a id="distribution"></a>

## 分发

Wharf 分发记录是发布 marker 分发进度的权威。需要 stable 发布的 Issue 须保持开启，直到记录确认该 stable marker 已完整分发。源码合并、发布 tag、工作流结论或 registry 观察都不能单独结案。Wharf 只记录分发，Issue 生命周期由 Issue 治理。

<a id="product-version-semantics"></a>

## 产品版本语义

PerishLab 产品统一采用以下版本语义。相较于上个正式 stable，schema 和对应测试所表达的边界有变化则推进 Y，边界不变则推进 Z。X 由用户显式手工决定。变更大小、Issue 类型、作者意图和仓库习惯均不得另定语义。研究与用户决策见 PerishLab/.github#176，首阶段实现与激活由 #178 承载。

Schema 包含产品表达的公开接口、格式和行为契约。测试表达断言、覆盖与运行条件。旧承诺新增覆盖或纠正错误断言，只要所表达的边界变化，仍须推进 Y。修复若恢复同一边界则推进 Z。测试实现变更或大型重构只有在准确判定边界不变时才可保留 Z 语义。字节差异或用例名不变均不能单独裁定语义等价。

各产品拥有自己的边界与版本。共享用例须指明实际验证了哪些产品边界，准备依赖或运行时 fixture 不自动成为被验证对象。共享 Scene generation 的变化不会让所有消费者自动推进 Y，但可能使某消费者按现有材料契约取得的资格失效。

比较须绑定上个正式 stable 及其 X.Y 系列的初始边界锚点。同系列的每个后续 Z 必须维持该边界，连续局部审查不得放行累积漂移。边界观察和审查须绑定确切源码、schema、用例覆盖、材料与比较输入。历史缺失、材料不可读、身份冲突或语义影响未解均为未知，禁止当作空边界或边界不变。移除声明或覆盖不能静默退出已激活要求。人工或获授权的 Agent 须记录实际审查依据，机械校验该绑定不足以证明任意程序等价、审查权威真实或 X 已获用户授权。

Beta 和 RC marker 保持各自确切的候选身份。输入变更后须在分发或晋级前重新裁决。继续执行 marker 递增规则。若放弃已公开的较高 Y 候选导致没有任何符合语义的 Z 能超过它，须停止并记录冲突。禁止虚构边界变更、自动推进 X 或移除公开材料来规避排序。只在所要求的语义维度内选取可用值，Y 和 X 重置下位分量。stable 晋级仍须满足既有同源码和预发布已完成的要求。

既有 API 与 estate 连续性、依赖政策仍适用。版本语义不承诺 API 兼容性，也不允许破坏 estate。Guard、鉴定、内容关联、清理和分发仍须分别取证。边界不变不能恢复已失效的鉴定资格。

版本语义全域适用。只有匹配的正式生产方和消费方、实际采用以及真实正反 canary 均已验证，才可在显式的产品、平台、介质范围内激活机器执行。未激活的产品同样须遵守语义规则并据实审查，未知或不完整的覆盖不能申报全域成功。先建立真实基线，禁止重写历史发布或声称其当时合规。缺基线时禁止默认推进 Y 或 Z。Plumb 拥有共享声明与裁决协议，Seatrial 负责测试与执行，Wharf 独立验证并保存发布证据。首阶段先鉴定 Plumb 与 Concord，再将经验证的机制扩展到其他产品和发布形式。

<a id="tool-versions"></a>

## 工具版本

所有第一方内容一律跟随最新 stable，零例外、零缓冲。第一方工具或分发引用只写 channel，禁止指定版本、digest 或 commit。第三方引用按 [组织工作流](#organization-workflow) 固定。实际运行的版本须记入运行日志及证据。第一方包依赖要求使用 `0`，保留提交的锁文件。

组织 Guard 验证前将第一方包（`perish` registry 的 crate 和 `@perishlab` npm 包）解析到最新 stable。第一方锁条目滞后允许通过，和最新 stable 不兼容则失败。本地 pre-commit Guard 使用已提交的锁文件。证据须声明运行上下文并记录实际解析出的确切包版本。registry 不可读为未知，不能视为验证成功。

Wharf 发布构建采用同一第一方解析规则，将确切版本写入分发记录。每次验证或构建均须读取当前最新 stable。交付前解析结果若改变，须重新验证，因为证据只覆盖原组合。第三方包继续按 Plumb 规范锁定。`follow` 收敛已提交的清单和锁文件，锁文件新鲜度不设为 CI 门禁。Plumb 拥有包解析和证据实现。

Plumb 是静态仓库规范的唯一法源，其规则与 Cookbook 具有规范效力。全域 Node、pnpm 和 Rust 版本只存在于 Plumb（`plumb metadata`），Doctor 拒绝仓库另行声明工具版本。

环境提供全域版本。CI 在 Images 环境运行，其构建配方按 `plumb metadata` 取证。本机按 `plumb cookbook env.toolchain-domain` 安装。禁止使用 Corepack，因为其 shim 会在 Plumb 外决定 pnpm 版本。Doctor 拒绝工具版本与全域不符的环境。Guard 拒绝运行中发生工具变化，只可在该机器没有 Guard 运行时安装或替换工具。

升级工具版本须先通过一个变更 `plumb metadata` 的 Plumb stable，再发布从它构建的 Images stable。各仓库无需修改。

## Bailiwick configuration and norms

PerishLab 封域工具配置有五个仓库级权威面，分别为 `plumb.toml`、`ectropy.toml`、`runseal.toml`、`locus.toml` 和 `sidecar.toml`。目标契约将全域仓库政策及封域工具默认值收敛到 Plumb Depot（`configuration`），受管仓库仅以 `plumb.toml` 声明仓库身份和特有值。全域工具链版本由 `plumb metadata` 给出并绑定 `Images` stable，Plumb CLI 和 Cookbook 仍按 [工具版本](#tool-versions) 治理。相关决策见 PerishLab/.github#218。

外部生态配置（`.cargo/config.toml`、`.npmrc`、`biome.json`、`.gitignore`、`.gitattributes`、`Cargo.toml`、`package.json`、`tsconfig.json`、`Containerfile` 及类似工具文件）和仓库本地服务或运行时配置（`ensign.toml`、`codehull.toml` 和被 Git 忽略的本地 `santi.toml`）留在收敛范围之外。外部依赖和运行时契约须在仓库根级显式公开，禁止藏在全域包装层后。

分阶段铺开由 Project #7（`PerishLab · Bailiwick convergence`）跟踪。在消费工具发布并通过鉴定、逐仓退役之前，独立 `<tool>.toml` 文件仍有效。本 Charter 同时记录当前迁移事实和目标契约，按 [Gaps](governance/bailiwick.md#gaps) 明示完成范围。

<a id="floating-latest-depot-configuration"></a>

### Depot 配置跟随最新 generation

此迁移起点的事实是 Wharf Depot 只交存 `changelog`、`skill` 和 `scene`，Plumb 的 `proof.depot` 对编入的 `crates/cli/rules` 取哈希，独立 `<tool>.toml` 仍在使用。下述随最新 generation 浮动的 Depot `configuration` 规则是目标契约，须待 Wharf、Plumb 和 Ectropy 发布支持并通过 `PerishLab/plumb` canary 后激活。

目标契约将全域仓库政策和封域工具默认值从 Plumb 编译产物迁出，改由 `channels/stable/configurations/latest.json` 指向当前的 Plumb Depot `configuration` generation，仅 Wharf 可交存。

本地 `plumb guard`、`plumb doctor` 及 CI Guard 一律 fail-closed。Depot 不可达、签名或 digest 有误、generation 缺失均判作 `unknown` 并拒绝。禁止静默回退到未验证或陈旧缓存。

Guard 证明的 `proof.depot` 必须绑定解析出的确切 Depot generation SHA256。在 `plumb land` 和 CI 时，`proof.depot` 必须严格等于当前浮动的最新 `configuration` generation。若 Depot 在本地提交后、落地前已推进，须对当前 generation 重跑 Guard，以符合 [工具版本](#tool-versions) 的零缓冲规则。单次 Wharf `ship` 的准备快照跨 Job 固定已解析的 `configuration` generation，使并发发布规范不会切分正在进行的发布。

推进 `channels/stable/configurations/latest.json` 同步切换各仓库的本地 `plumb guard`、`plumb doctor`、`plumb land`、CI Guard 和独立 `ectropy .`，无需等待 Plumb 或 Images 发布。已准备的在途 Wharf `ship` 快照仍隔离在其绑定的 generation。若 Depot generation 损坏，只需由 Wharf 显式回滚或改指已发布且验证过的不可变 generation，无需重建 Plumb 或 Images。

回滚保留审计谱系。仓库和工具仍只引用 `channels/stable/configurations/latest.json`，禁止客户端固定 digest、设置缓冲或用缓存兜底，只有 Wharf 可改权威 channel 指针。保存损坏 generation 生效期间证明中确切的 `proof.depot` SHA256。Wharf 回滚 `latest.json` 后，仍持有受损 `proof.depot` 的未落地拉取请求会在 `plumb land` 与 CI 的等值检查中失败，须按恢复后的 generation 重跑 Guard。规则退役（#210）、政策快照身份（#214）、零缓冲影响范围和受损 stable 分类（#215）各保原治理范围，本契约不抵触或结清它们。

<a id="ectropy-singleword-and-name-ownership"></a>

### Ectropy 的 `singleword` 与名称归属

Wharf、Plumb（`v0.166.0+`）及 Ectropy（`v0.19.0+`）已上线 Depot `configuration` 支持和无条件的 `singleword` 强制执行。独立 `ectropy.toml` 只支持尚未收敛到 `plumb.toml` 的过渡仓库。

Ectropy 保留既有结构、限额、注释、语法许可与禁用、测试规范。废除 `singleword` 白名单和退出豁免，包括 `[[vocabulary.term]]`、`[[boundary]] allow = ["word"]` 和 `[word] single = false`。

`singleword` 依跨语言的名称归属原则执行。仓库声明的标识符必须是单字，包括 `use a::b as foo_bar` 这类显式本地别名。承接外部命名空间名称的绑定自然不属于该规则的管辖范围，包括 `use`、`import` 声明、Rust trait 的 `impl ... for ...` 成员签名、`extern` FFI 符号及类似外部宿主或运行时契约。此规则不设白名单豁免。

有效 Ectropy 政策由 Plumb Depot `configuration` 默认值与 `plumb.toml` 的 `[ectropy]` 合成。独立 `ectropy .` 消费同一有效政策，Depot 不可达或验证失败时同样 fail-closed。`plumb guard` 将已解析的 Depot generation 传给 Ectropy，保证两者裁决同一确切快照，避免 TOCTOU 分裂。`plumb.toml` 的 `[ectropy]` 只可设置仓库特定范围、许可和禁用，禁止重引入 `[word] single = false`、`[[vocabulary.term]]` 或 `[[boundary]] allow = ["word"]` 等 `singleword` 豁免。无需 `plumb.toml` 的仓库直接消费 Depot `configuration` 默认值。

<a id="canary-obligation"></a>

### Canary 义务

变更 Wharf Depot `configuration` 交存与生效规范发布、Plumb Depot `configuration` 消费、Wharf Guard 权威或 Ectropy `singleword` 强制执行，均属于必需门禁机制变更。各项均须遵循 [组织工作流](#organization-workflow) 所定 `PerishLab/plumb` 的真实 `plumb land` canary 规则。承载此类变更的 Issue 须保持开启，直至将分发后 `PerishLab/plumb` 的真实 `plumb land` canary 拉取请求记入该 Issue。

<a id="organization-workflow"></a>

## 组织工作流

本仓库可承载由 GitHub ruleset 直接选取的组织治理工作流。此类工作流只负责提供方触发、固定调用已发布的控制面命令、发布该命令自身的证据，以及跨运行传输该命令自行声明的编译材料包与只读规格对象缓存。禁止包含产品门禁、仓库结构政策、发布生命周期、路径过滤或目标仓库调用方。

本仓库没有产品，因此本仓库中的该 Job 跳过，本仓库的 Issue 仍遵循本文。ruleset 在目标仓库的事件上下文中运行同一源码。

组织 Guard 工作流检出确切事件 SHA，使用显式运行时选择器调用 `plumb guard`。Job 在公开的 Images 环境 `ghcr.io/perishlab/images:stable` 运行，Rust、Node、pnpm、Python 和常用工具前置条件在启动前已确定。Doctor 验证它们符合 Plumb 持有的 [全域版本](#tool-versions)。禁止工作流选择产品门禁或安装影子工具链。构建缓存仍由 Guard 管理。

有根级 `Cargo.lock` 的仓库启用 Guard 编译缓存（`PLUMB_GUARD_COMPILER_CACHE=sccache`），并用已发布的 `plumb cache transport` 声明、恢复及保存编译材料。产品拥有不透明材料包、键、身份、内容验证与新鲜度，工作流只传输声明的路径。当前确切容器 ID 供 Plumb 独立观察并绑定不可变镜像。禁止通过材料包传输源码工作树、Git 管理数据、租约或 Guard 裁决。仅在 Guard 成功后发布有内容的材料。缺失、拒绝、过期或被逐出的材料仅影响性能。

根级 `simplex.toml` 受管的 Pure Simplex 工作区可用 `plumb cache transport` 声明、打包及恢复只读验证规格对象缓存。恢复后须按内容寻址的 SHA-256 摘要逐项离线复验。

GitHub cache 受 ref 约束。此工作流用仓库 artifact 传输材料。Plumb 核实一次成功的权威 Guard 尝试所绑定的确切 head 树位于已抓取的默认分支历史时，新 PR 可取其材料包。读取须有 `actions: read`，Job 保留 `contents: read`，没有写权限。单独发布 artifact 不建立默认分支验收或当前裁决。Plumb 限制查找与下载，验证 artifact digest 和材料包，并将读凭据与仓库执行及 artifact 存储隔离。查找、恢复或保存失败时仍须运行实际 Guard。材料 artifact 七天后过期，传输压缩归 Plumb。禁止把同一材料重复上传至 Actions cache，以免增加时间和存储开销且无法为新 PR 提供共享预热。禁止新增默认分支填充工作流或目标仓库工作流。

Guard 用 `--json` 运行，将运行时文档写入 Job 日志并保持命令退出状态。仅在成功时，Job 尝试上传可复用副本为运行 artifact `guard-runtime`，供 Wharf 发布计划在完全相同的包组合上复用裁决。Wharf 以自行解析的组合复核该文档，且独占自身记录的写入权。工作流没有 Wharf 凭据，只具 `contents: read` 与 `actions: read`。

副本限一分钟尽力上传，失败记警告，原成功裁决仍有效。复用证据缺失、过期、不可读或未通过鉴定时均不授予通过。在没有其他合格记录时，Wharf 在自身确切准备快照上运行 full/head Guard。实际 Guard 失败仍阻止交付。冻结计划所需证据及 Wharf 的权威计划、workload 和发布写入均为硬性要求，缺失或失败不得当作缓存未命中。

组织 CI Guard 禁止读取或信任任何本地 `Plumb-Guard-Proof`。仅在远端全强度洁净室模式（`PLUMB_GUARD_STRENGTH=full`、`PLUMB_GUARD_BOUNDARY=head`）下，才可用只读 `actions: read` 从同仓库、同工作流的成功运行中读取 `guard-runtime` artifact，复用未改域的动作裁决。源运行绑定的确切 head 树须位于已抓取的默认分支历史内。`repository`、`plumb`、`depot` 世代、`platform`、`ci-latest` 第一方包解析组合、不可变容器镜像摘要及单动作 `(name, input, world)` 须逐字段全等。运行时证据与诊断均须记录复用的源运行标识。任何字段失配、包滚动、拉取失败或摘要异常均须回退至完整实跑。

工作流还要求已发布的 Plumb Guard 和材料传输命令在源码工作树外写有界诊断记录，每次调用新建文件。报告记录单调时钟的阶段预算、可用输入和工具身份、复用情况与部分采集，禁止据此批准裁决或材料复用。既有套件输出仍留在 Job 日志。独立的 `guard-diagnostic-<attempt>` artifact 在成功、失败或取消后尽力发布，上传限一分钟，保留十四天。诊断不得改变验证退出状态、必需检查或权限。未记录结束、artifact 缺失或过期、runner 被终止均标作部分证据或未知。排队、Job 及上传耗时与尝试归属以提供方 Job 和 step 记录为准。

私有 `@perishlab` npm 包使用组织 secret `PERISHLAB_PACKAGES_READ`（classic `read:packages` token）读取，Job token 无需包权限。公开 Images 环境无需 registry 凭据，引用其 `stable` tag，由 Wharf 分发 Images stable 时推进。Job 日志须记录实际运行的镜像 digest。

工作流运行的全部第一方内容跟随最新 stable。Images 环境用 `stable` tag，Plumb、Ectropy 和 Simplex 用各自管理器的 stable channel。Guard 证据绑定实际运行的 Plumb、Ectropy 及适用工作区的 Simplex，Job 日志记录镜像 digest，每个提交均可查到确切裁决依据。收紧规则的 stable 一经分发即应使受影响拉取请求变红，禁止为规避此信号而固定版本。

必需门禁的机制变更须经一次在新机制下成功的 PerishLab/plumb 真实 `plumb land` 才算完成。铺开责任方先承接 canary，避免其他会话的交付成为首个失败合并。将既有规则接入其他仓库时遵循下述验收。

规则行为、强制执行方式、必需工作流和工具参数均保持原样且既有保护持续生效时，可直接接入。加入规则后，目标仓库的首个真实拉取请求须通过适用检查并实际合并，合并即结清接入验收，无需 Plumb 变更。

Canary 覆盖 Guard 规则行为与强制执行、必需工作流、Plumb、Ectropy 和 Images 检查机制的变更。

- 有限范围的机制变更（如执行方式、规则参数或已变更机制的仓库选择）首先只面向 PerishLab/plumb。一次真实 `plumb land` 成功后才扩至全部目标仓库。将仓库加入未变的规则按上文接入办理。
- 必需工作流变更一合并即全域生效，因为 ruleset 要求 `main` 上的 `guard.yml`。作者须在合并后立即于 PerishLab/plumb 的组织 Guard 下落地。
- Plumb、Ectropy 或 Images stable 会同时改变各仓库的门禁。发布者须在 stable 分发后立即于 PerishLab/plumb 的组织 Guard 下落地。
- 允许上述变更与 canary 落地之间的时间窗口。
- 机制变更发生时若无待落地 Plumb 变更，则下一项真实落地作为 canary。承载机制变更的 Issue 保持开启，直至在其中记录 canary 拉取请求。

Ruleset 按 `main` 上的路径要求 `guard.yml`，不指定 commit SHA。拉取请求按最近一次事件时的工作流裁决。在工作流变更前开启的请求须触发新事件（push 或关闭并重开）才能采用新工作流，rerun 沿用原工作流。

第三方引用须不可变，每个 action 按 commit SHA 固定，GitHub 托管 runner 类别须显式声明。第一方产品仅按 channel 引用，禁止固定。实际运行内容记在 Job 日志与 Guard 证据中。

<a id="guard-and-windtun"></a>

## Guard 与 Windtun

Guard 与 Windtun 分属独立测试范围。Guard 验证源码闭包准入，包括仓库结构、依赖、静态约束和自包含行为。Windtun 在真实外部环境中通过集成行为鉴定已分发产物。Seatrial 执行 Windtun 套件，ship 编排执行，stable 晋级消费鉴定证据。两者连同上下游检查构成工作环境的质量保障。

初始测试归属模型见 PerishLab/.github#127，交付与 Windtun 设计见 #142、#148，全域契约由 #149 引入。每个仓库、Member 及审查者须按此边界放置测试。

仓库内只保留无需外部服务的测试。行为测试在进程内经自有 router 或 library 操作内存或文件存储。另保留一层精简的自有可执行文件冒烟测试，覆盖调用流程和拒绝、一个实际提供服务的健康检查，以及需用真实 socket 的客户端，由测试持有监听器或使用端口 0。产品 `src` 禁止测试专用开关、模式或导出。

需要 Postgres、S3 等真实服务、多个服务进程或多个产品的测试一律置于 `PerishLab/seatrial`。其 Windtun 用例按黑盒执行，仅通过公开接口驱动正式分发的非 stable 产物，包括 HTTP、CLI、wire protocol 及文档声明可执行文件会读取的文件。禁止链接产品 crate。须以此方式测试的组件要发布可执行文件，Keel 因此交付 `keel-api` 和 `keel`。

没有适当可执行消费者的纯公共库有一项窄例外。能够覆盖承诺行为时，优先使用真实消费者的公开可执行接口。否则 Seatrial 可拥有独立的 conformance 可执行文件，仅通过公开 API 链接库。禁止链接普通产品内部实现、私有 API 或实现文件。禁止为该测试给库增加产品 CLI、API、测试专用开关或导出。例外见 PerishLab/.github#146。

Conformance 可执行文件和断言归 Seatrial scene。运行证据须同时绑定所测确切库包、源码、依赖解析、可执行文件及真实服务身份。第一方包要求仍按全域最新 stable 政策。候选源码测试须显式标明并遵循当前候选准入协议，正式发布包的实际消费仍须独立验证。例外仍遵循 lane 隔离、清理要求及当前套件的非门禁地位。

Seatrial 为每次运行分配 lane。各网络和卷都带 `perish.owner` 与 `perish.lane`，禁止发布宿主端口。用例驱动的可执行文件以 `<component>.<ns>.internal` 在端口 8080 响应。清理不得留下带该运行 lane 标签的资源。每个用例使用新建的专属数据库、estate 文件或 bucket，禁止重置共享状态。

<a id="product-declaration-and-execution"></a>

### 产品声明与执行

产品在自有 `plumb.toml` 声明 Windtun 要求。顶层 `[windtun]` 与 `[guard]` 同级，独立测试范围沿用同一配置入口。Plumb 拥有共享声明契约、解析及静态验证。Wharf 消费绑定确切源码与清单的规范化结果。源码 Guard 可验证契约，禁止执行已发布产物套件或为 PR 增设黑盒等待。旧 `[guard.seatrial]` 仅作迁移输入，新旧声明并存须拒绝，禁止静默覆盖。

Scene 经 Depot 独立分发。Seatrial 按当前第一方政策跟随正式的 runner 和 scene channel，记录确切解析身份。它创建隔离 lane，驱动公开产品产物，无需检出产品源码或在运行时执行 Cargo 构建。上述公共库 conformance 窄例外保留独立的包、程序及解析证据。候选测试仍须与所鉴定正式发布的实际消费分别取证。

当确切的非 stable 分发就绪后，Wharf 默认启动已声明的 Windtun 阶段。就绪须以确切源码与发布尝试的权威分发记录完成为准，工作流标题或结论不足以证明。Windtun 是独立的分发后阶段，可编排为 Job 或工作流。分发完成与鉴定各自独立，Windtun 失败或重试不改写产物是否已分发。

跨 Job 证据复用 Wharf 现有 workload/blob 协议。每次执行尝试有不可变身份，确定性构建复用也不能跳过必需测试。失败、取消和未完成的尝试仍保留为证据。Blob 存在或哈希相符不足以证明通过或签发方可信。Seatrial 执行端不持发布凭据，由可信控制面验证完整性并记录结果。

<a id="qualification-and-stable-promotion"></a>

### 鉴定与 stable 晋级

Stable 晋级必须持有覆盖待晋级内容的有效非 stable Windtun 通过凭证。凭证只授予鉴定资格，不执行或授权其他发布。产品声明要求，Seatrial 执行，Wharf 验证并公布鉴定证据，晋级消费者使用前须验证该证据。

鉴定绑定实际产品和服务组合、声明及必需覆盖、scene generation、runner 及运行时身份、发布上下文、完整用例结果和成功清理。跨产品通过只证明所记录的组合。诊断子集、缺用例或平台、部分报告、取消、清理未知、必需证据不可用、身份错误或记录不可信均不得用于晋级。移除声明或历史字段缺失不得作为通过豁免。

源码 commit 相同、版本号、OCI tag、工作流绿灯、运行 Artifact 或自报 workload key 都不能替代内容关联证明。晋级须复用经过测试的内容，仅允许在相应平台及介质上已证明等价的身份绑定、签名或打包转换。差异未知或有效输入变更，须再做非 stable 测试，不得从同源码推定等价。Linux 证据不足以证明 Windows、macOS 或其他发布介质等价。证据里的解析版本和 digest 用于标识实际运行输入，不得用于绕过最新 stable 政策的配置固定。

可信结果通过产品既有发布权威公布，完整负载仍走既有 workload/blob 机制。发现指针不能代替不可变证据引用。消费者核对当前要求、覆盖及实际输入身份，须拒绝组合变更、政策失效或撤销。旧的绿色结果无法消除已知的新失败。禁止自行引入有效期或不稳定测试豁免。

Plumb 提前拒绝不合格晋级，Wharf 在发布边界独立执行相同鉴定契约。直接 dispatch 或 stable 重试不得绕过。发布准备须在不可逆写入前检查内容关联，发布回读及最终稳定指针推进时再次验证合格引用。此流程不承诺跨 registry 原子事务。

<a id="rollout"></a>

### 铺开

阶段 1 的观察套件和阶段 3 的 PR 候选方向属于历史铺开记录，现已切换至上述非 stable 分发就绪后的默认路径。Windtun 不要求 PR 等待。源码交付、安装能力、持久鉴定和强制晋级分别验收，治理文档单独合并不足以证明安装能力、持久鉴定或强制晋级。

通过 #142 的显式叶节点逐步扩展实现和强制执行，各有对应产品、平台、介质证据和真实 canary。对应实现和 canary 验证前，只记录已观察事实及未知覆盖，禁止声称晋级门禁已激活。已激活范围内必须鉴定。铺开覆盖不改变目标契约，未支持范围不得记录为检查成功。

<a id="concurrency-protection"></a>

## 并发保护

执行保护独立于业务。Radicula 持有 Rust 锁工厂、作用域执行适配器、方法宏及底层承载算法。Radicula 在 PerishLab 库依赖图中仍是封闭的根 workspace。其 Rust 库可按 DAG 相互依赖，但任一库均不得触达其他 PerishLab 产品库。公开能力各保独立职责，共用一个发布版本。技术 crate 分组只描述能力，不授予依赖豁免。调用方负责资源身份、锁键及锁域选择、准入政策、事务、数据一致性、权限及恢复。

根边界覆盖 normal、build、dev、proc-macro、可选及平台依赖分支，包括经过第三方包的路径与生成代码的依赖要求。内部环与跨域路径都是违规，未鉴定的闭包证据视为未知。实际依赖边由 Cargo 清单定义。用于检查、交付和分发的已发布域内 CLI 执行处于库依赖图之外。未支持的包管理器或目标覆盖不受此 Rust 契约鉴定。

一次作用域调用拥有获取、执行和释放职责。成功、业务失败、panic 展开和异步取消均须结清本地保护。清理失败时保留业务输出或失败信息，显式记录准入不确定性，禁止静默允许另一次执行。租约、续期和 fencing 只按实际后端保证鉴定，不承诺回滚或远端写权限。进程 abort 或机器丢失不会运行语言清理，须依赖底层承载机制独立验证过的恢复保证。

为预期并发域保留稳定的 factory/gate 绑定。每次调用新建绑定无法共享互斥。既有文件保护须保留原始打开句柄和游标，禁止静默重开或克隆文件。长会话必须持有 Permit/Held 贯穿整个会话，禁止把保护区间缩至单次 IO。保留的 File 返回兼容适配器须声明生命周期，并委托底层承载算法。

有类型数据的 Mutex/RwLock 继续负责安全可变访问。Unit 负载本身不足以证明锁仅用于执行保护，外部数据或 poison 协议可能依赖它。必须先审查实际调用方、身份、持有区间及故障契约，方可迁移。跨语言消费者以原生机制满足同等作用域释放和并发保证，本阶段无需 Rust FFI 或跨语言 SDK。

指定承载实现之外的原生锁须给出确切技术处置，包含解析出的调用和类型、生产或测试角色、所属协议、持有与释放证据、cfg 和平台及验证。互操作 fixture、标准 IO 同步与数据保护角色各异。Cargo.lock 文件名或位置式 FileExt IO 不构成执行锁发现。禁止用整路径豁免或固定版本代替处置。

盘点须绑定仓库 commit、相关依赖及工具身份、源码位置、解析或推断的类型证据、锁域与生命周期，以及 feature 和目标覆盖。动态、生成、被宏隐藏或未支持的情况记为未知。检查与实际执行须分别取证。每个已激活范围须记录经验证的规则、已分发且已安装的工具、实际激活以及真实 land canary。新仓库、调用、feature 和目标均进入覆盖，未读或未支持范围不得报为全域通过。

<a id="repository-defaults"></a>

## 仓库默认项

本仓库的 Issue 表单及拉取请求模板是 PerishLab 人工工作的默认项。Auto Issue 按注册正文契约由程序创建，不设人工表单。禁止创建空白 Issue。Plumb 拒绝仓库本地表单和模板，例外须先修改本政策。

仓库 `AGENTS.md` 只写产品特定约束与例外，并显式链接本治理法源。工作开始时及交付或关闭 Issue 前均须阅读本文。根级入口必须能让读者直接找到法源，不能依赖产品 Skill 提供入口。禁止复制本组织协议。无法读取法源时须报告权威缺失，禁止凭记忆重建。

<a id="maintenance"></a>

## 维护

This repository is maintained manually.

本仓库手工维护，禁止添加产品本地工作流、发布生命周期、生成投影或 Plumb 配置。GitHub 拥有 Issue 类型和关系，本仓库拥有默认表单、组织治理工作流源码及其投影的人类可读协议。

Wharf 分发 Plumb，因此不受它治理。Wharf 无 Plumb 配置，其工作流和门禁由自身 `AGENTS.md` 说明。Wharf 唯一门禁是本仓维护的 `.githooks/pre-commit`，其工作流负责编排，Plumb 只检查声明结构。默认分支仍受组织 ruleset 约束，变更须经 squash 拉取请求，禁止强推或删除，不要求状态检查。其 Issue 和拉取请求仍遵循本文。
