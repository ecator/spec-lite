<div align="center">
  <img src="./assets/icon.svg" alt="spec-lite" width="96" height="96" />
  <h1>spec-lite</h1>
  <p><strong>面向新一代前沿 Coding Agent 的极简、Git 原生规格驱动开发（SDD）Skill。</strong></p>
  <p><a href="./README.md">English</a> | 简体中文</p>
</div>

市面上主流的 SDD 框架（如 Spec-Kit、OpenSpec、Kiro）大多诞生于早期大模型能力不足的阶段，本质上是沉重的“补偿性 Harness”——它们引入了专用 CLI、死板的语法句式（如 EARS `WHEN ... THE SYSTEM SHALL ...`）、繁琐的 `changes/` 差分目录，以及动辄上千行的多文件流水线（`requirements.md` + `design.md` + `tasks.md`）。在今天强大的大模型面前，过度复杂的仪式感反而会导致 **AI 八股文泛滥**、**上下文污染** 和 **人工审阅疲劳**。

`spec-lite` 将 SDD 浓缩为不可约简的最小骨架：**`docs/specs/` 下按模块就地演进的活文档（支持从单层平铺平滑演进到分组目录，复杂系统可按需配 `docs/architecture.md`）、编码前唯一硬卡点、严苛的反八股高密度原则，以及实现后的自动防漂移回写**。其余过程拆解交给大模型自主判断，领域特殊要求交给具体项目按需定制。

---

## 为什么选择 `spec-lite`？

| 维度 | 传统重型 SDD 框架 | 普通对话 Plan Mode | `spec-lite` |
| :--- | :--- | :--- | :--- |
| **工具与接入成本** | 需装专用 CLI，背诵 5~8 个子命令 | 零配置 | **零 CLI 依赖，单一通用 Agent Skill** |
| **文档沉淀形态** | 多文件套路 + `changes/` 差分目录，极易审阅疲劳 | 聊完即丢，无长期架构沉淀 | **`docs/specs/` 模块活文档（按需配 `docs/architecture.md`），Git 原生管历史** |
| **实施步骤拆解** | 落盘静态 `tasks.md` 微操每一步 | 模型运行时动态规划 | **模型运行时自主规划（不污染 Spec 文档）** |
| **模板约束风格** | 僵化章节标题与强制语法句式 | 无结构约束 | **限 4 大核心要素、不限章节标题，严禁八股废话** |
| **人工确认卡点** | 3~5 次连续暂停审批 | 随意 | **编码前唯一硬卡点（在 IDE 直接审阅干净的 `git diff`）** |

---

## 核心设计理念

### 1. 按模块就地演进与弹性层级（`docs/specs/` + 可选 `docs/architecture.md`）
模块规格存放在 `docs/specs/` 下随需求迭代**直接就地修改**，目录层级随项目复杂度弹性伸缩：
- **默认平铺，按需分组**：中小型单体项目默认单层平铺（`docs/specs/<module>.md`）；多包 Monorepo、前后端同仓或拆分后的复杂业务域可扩展为两层分组（`docs/specs/<group>/<module>.md`）——严禁脱离代码拓扑的深层嵌套与单文件套壳目录。
- **纯粹的 `docs/specs/` + 可选 `docs/architecture.md`**：`docs/specs/` 内 100% 存放具体模块规格；当复杂多模块项目需要全局系统拓扑、顶层模块地图与跨切面全局约束时，统一放在外层的 `docs/architecture.md`，避免全局文档与模块文件混杂。
- **Git 即演进历史 & 零索引冗余**：摒弃 `changes/` 差分目录、手动归档与多余的 `README.md` 目录索引，模型递归扫描 `docs/specs/**/*.md` 定位模块，人工通过 `git diff` 与 `git log -p` 审阅演进。

```text
# 小型 / 初期项目（默认单层平铺）              # 复杂 / Monorepo 项目（按需双层分组）
docs/                                          docs/
└── specs/                                     ├── architecture.md          # 可选：全局拓扑与跨模块约束
    ├── auth.md                                └── specs/
    └── billing.md                                 ├── api/
                                                   │   └── auth.md
                                                   ├── billing/
                                                   │   ├── invoicing.md
                                                   │   └── webhooks.md
                                                   └── web/
                                                       └── checkout.md
```

### 2. 限要素、不限标题（不含 `tasks.md`）
`spec-lite` 严格区分 **模块的长期目标态真相** 与 **单次任务的临时编码步骤**。Spec 内绝不记录分步实施待办清单；内置参考模板允许模型根据模块类型（后端 API、前端组件、CLI、核心算法库等）自由拟定章节标题，只需在 **1~2 分钟可读完的篇幅（约 40~150 行）** 内覆盖 4 个核心要素：
1. **职责与边界（Scope & Non-Goals）**：顶部注明关联核心代码路径，写明负责什么与**明确不负责什么**。
2. **核心设计与契约（Core Design & Contracts）**：关键接口、数据模型、状态流转与非显而易见的业务不变量（重类型/简表/紧凑 Mermaid 图，轻散文；无内容直接省略，禁填 `N/A`）。
3. **验收标准（Verification）**：可执行的测试命令与可观测的关键边界断言。
4. **关键决策记录（Decisions / ADR-Lite）**：底部用几行精炼记录关键技术取舍与“为什么这么选”。

### 3. 单硬卡点工作流（Single-Gate Loop）

```mermaid
flowchart TD
    Req(["用户需求"]) --> Triage{"1. Triage 分流：是否改变边界、契约或关键规则？"}
    Triage -->|"否（小修补 / 纯内部重构）"| Direct["遵守既有规格直接改代码"]
    Direct --> Done(["完成"])

    Triage -->|"是"| Clarify{"2. 是否存在高风险真歧义？"}
    Clarify -->|"是"| Ask["最多提出 3 个关键澄清问题"]
    Ask --> Spec["3. 就地更新 docs/specs/（全局边界变动时含 docs/architecture.md）"]
    Clarify -->|"否"| Spec

    Spec --> Gate{"唯一硬卡点：人工审阅文件 / git diff 确认？"}
    Gate -->|"需调整"| Spec
    Gate -->|"确认通过"| Build["4. Build & Verify（自主拆解编码并执行验收）"]
    Build --> Sync["5. Post-Build Sync（回写细微偏差与关键决策）"]
    Sync --> Done
```

### 4. 渐进式冷启动与粒度控制
- **存量老项目（触碰即建档）**：老项目无须一上来全库扫盘生成十几份文档；改到哪个模块，才为该模块逆向提炼基线并合入新规格（除非你主动要求全库盘点，否则不额外生成无关模块或 `docs/architecture.md`）。
- **0 到 1 新项目（从粗到细）**：初期从 1~3 个粗粒度平铺模块（甚至单文件 `core.md`）起步，默认不建 `docs/architecture.md`；待单文件超过 ~150~200 行或跨模块复杂度上升时，再拆分为同级文件或 `<domain>/*.md` 子目录，并按需引入 `docs/architecture.md`。

---

## 安装方式

```bash
npx skills add ecator/spec-lite
```

---

## 使用方式

### 1. 绑定项目规约（强烈推荐）

首次接入项目时，强烈建议先让 Agent 创建或更新项目根目录的 `AGENTS.md`（或 `CLAUDE.md`），将 `spec-lite` 工作流与项目技术栈规约写入其中。这样后续每次对话都会自动按 `spec-lite` 规范执行，无需反复提醒。可直接复制以下提示词发送给 Agent：

```text
请创建或更新本项目的 AGENTS.md（若项目已使用 CLAUDE.md 则更新该文件），保持精炼高密度：
1. 声明本项目使用 `spec-lite` 技能进行规格驱动开发（SDD），在 `docs/specs/` 下按模块维护就地演进的规格文档（默认 `<module>.md` 平铺，复杂项目按包或领域分组为 `<group>/<module>.md`；需要全局架构视图时维护在 `docs/architecture.md`）。
2. 提炼并写入本项目的核心技术栈、架构边界、编码规约以及标准构建/测试验收命令（存量项目请直接从现有代码库推断；新项目补充说明：[可选：在此填写技术栈与项目规约]）。
3. 保留文件中已有的有效项目规则，严禁堆砌冗长废话。
```

### 2. 日常开发对话

无需记忆任何专用 Slash 子命令，直接用自然语言对话，`spec-lite` 会自动识别三种工作模式（输出 Spec 的语言也会自动跟随你的对话或项目文档语言）：

- **日常新功能 / 变更开发**：
  > “给认证模块加上 GitHub OAuth2 登录支持。”
- **存量代码逆向提取 Spec**：
  > “帮我把 `src/billing/` 现有的核心逻辑逆向整理成 `docs/specs/billing.md`。”
- **审计并修复 Spec 与代码漂移**：
  > “检查一下 `docs/specs/auth.md` 和当前代码实现有没有出入，把偏差同步掉。”

---

## 项目级按需定制（零配置约定）

不同项目无需初始化配置即可按需扩展规范：

1. **复用 `AGENTS.md` / `CLAUDE.md`**：覆盖默认 Spec 存放路径、固定 Spec 输出语言、要求补充特定领域约束（如数据库迁移影响、安全审计、接口向后兼容性）或指定验收命令。
2. **自定义模板覆盖（`docs/specs/_template.md`）**：如果项目在 `docs/specs/_template.md` 放置了专属模板，`spec-lite` 会自动优先使用它替代内置参考模板。

如果项目有专属定制需求，可直接复制并按需修改以下提示词模板来更新 `AGENTS.md` 或 `CLAUDE.md`：

```text
请更新 AGENTS.md（或 CLAUDE.md），为本项目定制 `spec-lite` 专属规则：
- Spec 存放目录：`docs/specs/`（如需自定义路径请修改）
- Spec 文档语言：[例如：简体中文 / 英文]
- 领域专属规格要求：[例如：涉及后端存储变更须注明数据库迁移与回滚影响；对外 API 变更须说明向后兼容性]
- 必跑验收命令：[例如：`pnpm typecheck && pnpm test`]
- （可选）同时基于 `spec-lite` 内置参考模板，生成一份贴合本项目技术栈的 `docs/specs/_template.md`。
```

---

## 模块 Spec 示例（`docs/specs/auth.md`）

```markdown
# Auth

> **Code**: `src/auth/`, `src/middleware/requireAuth.ts`

## 职责与边界
负责用户凭证校验、会话 Token 签发/刷新以及请求鉴权中间件。

**Non-Goals**:
- 角色与细粒度权限判定（由 `rbac` 模块负责）。
- 用户个人资料与头像管理（由 `users` 模块负责）。

## 接口与安全契约
- `POST /api/auth/login` -> 响应体返回 `accessToken`（JWT，15m 有效），并通过 `HttpOnly; Secure; SameSite=Lax` Cookie 下发 `refreshToken`（32 字节随机串，30d 有效）。
- `POST /api/auth/refresh` -> 原子轮换 `refreshToken`；一旦检测到已消费的旧 Token 被重放，立即吊销该 Token 家族下的全部活跃会话。
- 登录失败无论邮箱是否存在，均走恒定时间比对并返回相同的 `401 INVALID_CREDENTIALS`；连续失败 5 次锁定账号 15 分钟。

## 验收标准
- **Run**: `pnpm test src/auth`
- 重放已轮换过的 `refreshToken` 时，关联会话全部失效并返回 `401`。
- 过期 `accessToken` 在中间件层直接拦截返回 `401 TOKEN_EXPIRED`，不触发下游数据库查询。

## 关键决策
- `2026-12`: 采用短效无状态 JWT + 数据库轮换 Refresh Token — 避免在边缘网关层引入强 Redis 依赖，同时保留退出登录和凭证泄露时的即时吊销能力。
```

## License

MIT
