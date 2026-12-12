# Bailiwick

一个 Bailiwick 将一个被探索的能力边界问题绑定到一个落地产品，是 PerishLab 全域最小的权责原子。对内采用同构治理结构，权责与实现透明。对外以唯一 Charter 和唯一 Promise 构成黑盒。全域同一概念只有一个公开接口和一个权责方。严禁建立缺少单一能力问题的纯库或杂物聚合仓。

## Standing

封域必须满足以下五项条件。缺任一项只可列为候选。

| 条件 | 判据 |
| --- | --- |
| Explored question | 记录探索的能力边界及此前承担该成本的一方。此项必填，未知时记录 `unknown` 与原因。 |
| Landed product | 已有可用门面，可查到权责、核心对象、不变量和最小常规流程。 |
| Native records | 决策、进展与验收只记入本封域的原生记录。 |
| Non-goals | 明确排除的职责，以此划定 Boundary。 |
| Exit condition | 写明何时 Split、Fuse、交接或 Retire。此项必填，未知时记录 `unknown` 与原因。 |

## Facades

每个封域有且仅有一个 Charter 和一个 Promise。

| 项目 | Charter（`AGENTS.md`） | Promise（`SKILL.md`） |
| --- | --- | --- |
| 读者 | 接手迭代者 | 产品使用者 |
| 目标 | 接手时守住现有契约 | 顺畅使用产品 |
| 判问 | 接手时必须掌握哪些约束？ | 使用时可以依赖什么？ |
| 必含 | 探索问题、权责、核心对象、不变量、Non-goals、原生记录位置、验证、退出条件 | 为使用者提供的能力、入口、最小常规流程、后续权威入口 |
| 排除 | 安装与调用入口、版本、Promise | Non-goals、原生记录位置、退出条件、验证 |

权责与核心对象由 Charter 定义，Promise 只引用。若必须使用两套彼此独立的 Charter 和 Promise，便是两个封域。由 marker 绑定的 product Skill 随产品 Depot generation 交付，并安装为受管席位。仓库内缺少该文件无法证明 Promise 缺失。

<a id="charter-skeleton"></a>

### Charter 骨架

受管仓库只允许根级唯一 `AGENTS.md`。Plumb 的 `document.*` 规则锁定以下标题及顺序，仓库拥有各段正文和子节。规则归属与铺开记录见 [PerishLab/plumb#831](https://github.com/PerishLab/plumb/issues/831) 和 [PerishLab/.github#237](https://github.com/PerishLab/.github/issues/237)。

H1 与七段 H2 均沿用单字骨架，对应 Standing 五项条件及 Charter 必含内容。

1. `# <Bailiwick>` 写封域名，附简短治理入口。
2. `## Question` 写探索的能力边界及此前承担成本的一方。
3. `## Responsibility` 写权责与核心对象。
4. `## Invariants` 写行为、状态与保管的硬性不变量。
5. `## Non-goals` 写划定 Boundary 的明确排除项。
6. `## Authorities` 指向原生记录以及 CLI、OpenAPI、配置或源码等权威面。分阶段迁移可用 `### Gaps` 记录缺口。
7. `## Verification` 写确定性本地检查和取证命令。
8. `## Exit` 写 Split、Fuse、交接或 Retire 的条件，或写 `unknown` 及原因。

<a id="unstructured-documents"></a>

### 非结构化文档白名单

受管封域只允许以下非结构化文档。纯业务案例数据仓适用例外。

- 根级唯一 `AGENTS.md` 采用上述骨架。
- Depot 中的 Promise 为单文件 `SKILL.md`，大小不超过 3072 B。
- 可选根级唯一 `README.md`，以及根级符合合规要求的 `LICENSE` 和 `CREDITS.md`。
- 复杂语言、协议或设计系统可用根级唯一 `DESIGN.md`，由 `AGENTS.md` 的 `## Authorities` 显式指认。该文件只写规格，禁写路线图或复述 Charter。
- 专设 `magic` 铅室封域允许为每个不可约底层算子配备伴生证明手册 `.md`，须由其 `AGENTS.md` 的 `## Authorities` 显式纳管；该手册仅记录数学/硬件推导、位布局、误差/溢出边界与退化条件。
- 专设 `workshop` 本机环境封域允许保有其设备、实例与域知识包 Markdown（`devices/**/*.md`、`instances/**/*.md`、`skills/workshop/**/*.md`），须由其 `AGENTS.md` 的 `## Authorities` 显式纳管。

除上述受控例外外，其余受管封域继续严禁散落局部 Markdown，禁止自由命名的 `ARCHITECTURE.md`、`docs/*.md`、`CLAUDE.md` 及子目录嵌套的 `AGENTS.md`。

## Boundary change

封域本身没有版本。交付物的版本归各交付物所有。改变 Charter 或 Promise 所述权责、核心对象、Non-goals 或 Exit condition 的 Issue 必须声明 Boundary change。排版和拼写修正无需声明。

封闭主权域、`simplex.seal/v1` 机械印章和多席位并行迁移为窄接口的激进演化提供条件，允许卸下历史包袱。接口保持窄小与内部深模块优化同等重要。边界内应充分实现整洁封装、复用和性能优化，但合入 `main` 分支的实现须恪守 `No Magic` 铁律——严禁将裸魔法常数或跳步推导直接落入业务仓 `main`（非 `main` 实验分支与 `ironbed` 可自由探索，定型合入时须在零注释与 `singleword` 词法下因果自证；确需突破可读性边界的不可约底层算子，仅可按下方准则收容于 `magic` 铅室封域）。

### 封域四态代谢

- **Spawn** 在出现独立的能力边界问题、且满足 Standing 五项条件后立域。
- **Split** 在概念熵超出上限时拆分，任一约束 `terms <= 20` 或 `V <= 96 + 2*N/5` 失守即触发。
- **Fuse** 在同一概念出现两个主权方，或封域间高频锁步共变时聚合，收敛为唯一公开接口与权责方。
- **Retire** 在能力已下沉为宿主权能或过渡期届满时退役。

已生效的封域变化记入 [`lineage.toml`](lineage.toml)：每条填写生效日期、动作、变化前后封域及职责、原生裁决 Issue。无前身或承接方时用空数组；证据不足不回填，从今后开始记录。`example` 仅示范格式，不是事件证据。

### `magic` 铅室封域准入五铁律

`magic` 是全域唯一具有正向价值的纯库封域，作为 `No Magic` 铁律的受控铅室逃生阀，其准入严守以下五铁律：

1. **不可约边界**：仅收容纯无状态数学、位运算、SIMD 或密码学底层算子，严禁混入业务逻辑、协议状态机或宿主 I/O；
2. **穷尽推演前置**：顶级推理模型已完成 **5 轮以上独立推演**，确证在自证可读表达下不存在更优雅的等价写法；
3. **渐近量级跃迁**：以大 O 表示法（时间或空间渐近复杂度）推算相较自证常规实现**明确高出一个数量级**（或具备密码学常数时间抗侧信道刚性约束），严禁仅为常数因子微调破例；
4. **一术一册一对拍**：算子源码严守零注释与 `singleword` 词法，必须配齐独立伴生证明手册 `.md`（写清数学/硬件推导、位布局、误差/溢出边界与退化条件）及朴素参考实现对拍语料（证明定义域内 `magic(x) == naive(x)`）；
5. **按需立域**：遵循 `Spawn` 规则，待首个满足全部判据的真实算子出现时正式创立 `PerishLab/magic`，严禁预建空壳仓库。

## Gaps

迭代中发现的缺口记入 Issue。Charter 只写当前已成立的事实，计划在原生记录中追踪。

## Authority surfaces

全域权威分工是唯一法源。仓库的本地权威面清单只列实际存在的入口，未列出的权威面仍受全域分工约束。

仓库级封域工具配置收敛以 `plumb.toml` 为唯一入口，外部生态与本地运行时配置留在收敛范围之外，分阶段迁移现状记在 `## Gaps`。细则见 [封域配置与规范](../GOVERNANCE.md#bailiwick-configuration-and-norms)。

## Words

`bailiwick` 的中文术语是「封域」。「结案」专指对 GitHub Issue 明确作出的验收结案裁决。

## Judging

判定封域时先仅凭 Charter 回答五项条件，再检查 Promise 是否引用权责而未复述。逐项记录未知项及原因，无法读取的答案一律判为未知。
