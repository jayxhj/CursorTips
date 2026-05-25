# Cursor 技巧专栏 · Day 1

> 主题：快捷键、Agent/Ask/Plan、@ 上下文、Rules/Skills、MCP

---

## 1. 三键分流：Chat / Inline / Agent

**适用场景**：不确定该用侧边栏、行内改，还是让 Agent 跨文件动手时。

**操作步骤**
1. **Chat**（`Cmd/Ctrl + L`）：问答、解释、小片段建议，不自动改仓库。
2. **Inline Edit**（`Cmd/Ctrl + K`）：光标处局部改写，适合单函数/单段。
3. **Agent / Composer**（`Cmd/Ctrl + I` 或 Agent 面板）：多文件、跑终端、提交等端到端任务。

**例子**：要把 `utils/date.ts` 里 3 处 `formatDate` 统一成 ISO——用 **K** 改当前函数；要顺带改 5 个 import 的组件——开 **Agent**，写清「只改日期格式，别动测试逻辑」。

---

## 2. Ask 模式当「只读顾问」

**适用场景**：读代码、架构评审、学陌生模块——**不想** AI 顺手改文件或跑命令。

**操作步骤**
1. 打开 Chat / Agent 输入区旁的模式切换。
2. 选 **Ask**（只读）。
3. 用 `@File` / `@Code` 点名范围，提问要可验证（「这段为何用 queue？」）。

**例子**：新人接手 `billing/webhook.ts`，切 Ask 问：「失败重试与幂等键在哪？」——得到带行号的解释，仓库零 diff。

---

## 3. Plan 模式先对齐再动手

**适用场景**：需求模糊、牵涉多模块、或你想先看步骤再批准实现。

**操作步骤**
1. 切 **Plan** 模式。
2. 写清目标、约束（不改 API、不新增依赖等）。
3. 审阅 AI 列出的步骤/文件清单，确认后再切 **Agent** 执行。

**例子**：「给设置页加导出 CSV，沿用现有 table 组件」——Plan 产出：改哪些路由、是否复用 `exportCsv`、测试点；你回复「第 2 步用现有 hook」后再让 Agent 写代码。

---

## 4. @ 精准投喂：File + Code + Folder 组合

**适用场景**：上下文太长、答非所问，或 token 浪费在无关文件上。

**操作步骤**
1. 输入 `@` 选类型：**File**（单文件）、**Code**（符号/选区）、**Folder**（目录）、**Docs** / **Web**（外部文档）。
2. 大仓：先 `@Folder src/features/auth`，再 `@Code validateSession`。
3. 在提示里写边界：「只基于上述上下文回答」。

**例子**：修登录 bug——`@Folder apps/web/app/(auth)` + `@Code useSession` + 一句「401 出现在 refresh 之后」；比 `@Codebase` 整库扫描更快、更准。

---

## 5. Rules 写「约束」，Skills 写「流程」

**适用场景**：团队要统一风格；某类任务（升级 Next、写 API）有固定 SOP。

**操作步骤**
1. **Rules**（`.cursor/rules` 或项目 Rules）：短句约束——语言、测试要求、禁止改哪些目录。
2. **Skills**（`SKILL.md` 或插件技能）：分步流程——何时用、先读什么、检查清单。
3. 在提示里 `@` 相关规则，或写明「按 xxx skill 执行」。

**例子**：Rule：`API 路由必须 Zod 校验`；Skill：`next-upgrade` 要求先跑 codemod 再改 `next.config`。Agent 改 `app/api/users/route.ts` 时会自动套校验，升级任务会跟 skill 顺序走。

---

## 6. MCP 把外部系统接进 Agent 工具栏

**适用场景**：需要查 Issue、调 API、读数据库 schema——不想手动复制粘贴。

**操作步骤**
1. **Settings → MCP**：添加 server（如 GitHub、Postman、内部 OpenAPI）。
2. 在 Agent 对话中说明用哪个能力（「用 MCP 查 PR #42 的评论」）。
3. 敏感操作前要求 Agent 先展示将执行的调用再确认。

**例子**：已配置 GitHub MCP——提示：「列出本 repo open 的 P1 label issues，按更新时间排序」；Agent 直接拉列表，你只需选一条继续 `@` 相关文件修。

---

## 速查卡

| # | 技巧 | 一句话 | 快捷键/入口 |
|---|------|--------|-------------|
| 1 | 三键分流 | 问→L，改一行→K，改一片→I/Agent | `Ctrl/Cmd+L` `K` `I` |
| 2 | Ask 只读 | 学代码、评审，零改动 | 模式 → Ask |
| 3 | Plan 对齐 | 先步骤后编码 | 模式 → Plan |
| 4 | @ 组合投喂 | File+Code+Folder 限范围 | 输入 `@` |
| 5 | Rules vs Skills | 约束 vs 流程 | `.cursor/rules` / Skills |
| 6 | MCP 外挂 | 外部系统当工具 | Settings → MCP |
