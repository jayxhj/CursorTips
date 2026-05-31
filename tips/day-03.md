# Cursor 技巧专栏 · Day 3

> 主题：Debug 模式、@Docs/@Web、Background Agent、Git/PR 工作流、快捷键进阶

---

## 1. Debug 模式：先复现，再修

**适用场景**：测试偶发失败、线上报错、Agent 连改几轮仍不对——需要**证据驱动**而非猜修。

**操作步骤**
1. 切 **Debug** 模式（Chat/Agent 旁模式切换）。
2. 写清**复现路径**：输入、环境、期望 vs 实际、相关 `@File` / `@Code`。
3. 要求 Agent **先定位根因**（假设 → 验证命令 → 结论），你确认后再允许改代码。
4. 修完后要求跑**同一套复现步骤**验证，并说明「为何这次不会复发」。

**例子**：`pnpm test auth.test.ts` 本地绿、CI 红——Debug 模式 + `@File .github/workflows/ci.yml` + `@Code validateToken`：「列出 CI 与本地 env 差异，用 `NODE_ENV=test` 复现后再改，禁止先改业务逻辑。」

---

## 2. @Docs / @Web：把官方文档当上下文

**适用场景**：用新 API、跟版本迁移、框架行为不确定——避免 AI 凭训练数据「幻觉」旧语法。

**操作步骤**
1. 输入 `@Docs`，选已索引文档（Next.js、React、Tailwind 等）或 `@Web` 指定 URL。
2. 提示里写**版本号**与**目标**（「按 Next.js 16 App Router，不要 Pages Router 写法」）。
3. 要求回答**引用文档要点**，再给出与本仓库一致的改法。
4. 大迁移：先 `@Docs` 读官方迁移指南，再 `@Folder` 限定要改的目录。

**例子**：升级 React 19——`@Docs React` + 「只改 `useFormStatus` 相关；`@Folder src/components/forms`；对照文档说明 deprecated API 的替代写法。」

---

## 3. Background Agent：长任务丢后台，前台继续写

**适用场景**：全仓 lint 修复、依赖升级、写测试覆盖——要跑 10+ 分钟，不想盯着等。

**操作步骤**
1. 在 Agent 输入区选 **Background / Cloud Agent**（或从 PR/Issue/Automation 触发）。
2. 模板写死：**分支名、范围、验收命令、禁止项**（「只改 `src/`，不碰 `docs/`」）。
3. 提交后去做别的事；完成后看 **diff 摘要 + CI**，有问题在新会话里 `@` 具体文件微调。
4. 大任务拆成「可合并的小 PR」，避免一个 Background 改 80 个文件难 review。

**例子**：「在分支 `chore/eslint-fix` 上，只修 ESLint error（warning 忽略），跑 `pnpm lint && pnpm test` 必须通过，不要重构。」——触发 Background，20 分钟后 review 12 文件的 mechanical fix。

---

## 4. Git/PR 工作流：让 Agent 会「提交边界」

**适用场景**：Cloud Agent、Automation、多人协作——需要清晰 commit/PR，而不是一个巨型 diff。

**操作步骤**
1. 在 User Rules 或提示里约定：**小步 commit**、**描述写 why 不写 what 流水账**。
2. 要求 Agent：改完 → 跑测试 → `git add` 限定路径 → commit → push 指定分支。
3. PR 描述模板：背景 / 改动 / 如何验证 / 风险；Automation 任务注明「无改动则 NOOP」。
4. Review 时 `@` PR diff 或具体 commit，让 Agent **只回应该 review 意见**，不要顺手改无关文件。

**例子**：「修完 webhook 签名验证后：单独 commit `fix(api): validate stripe signature`；PR 正文写 curl 复现步骤；若测试已通过则不要改 README。」

---

## 5. 快捷键进阶：少点鼠标，快切上下文

**适用场景**：高频切换文件、引用选区、打开 Agent——鼠标点菜单拖慢节奏。

**操作步骤**
1. **`Cmd/Ctrl + Shift + L`**：把当前选区加入 Chat 上下文（多段代码一次 `@`）。
2. **`Cmd/Ctrl + .`**：Quick Fix / 行内建议（视语言而定）。
3. **`Cmd/Ctrl + P` → `@`**：文件内符号跳转；配合 Chat 时先跳转再 `Ctrl+L` 提问。
4. **`Cmd/Ctrl + I`** 从编辑器带选区开 Agent，选区自动进上下文。
5. 在 **Keyboard Shortcuts** 里给「Add to Chat」「Toggle Agent」绑顺手组合键。

**例子**：review 时连选三处 `useEffect` → `Ctrl+Shift+L` → Chat 问「这三处依赖数组是否漏项？」——无需手动三次 `@Code`。

---

## 速查卡

| # | 技巧 | 一句话 | 关键动作 |
|---|------|--------|----------|
| 1 | Debug 模式 | 证据先于补丁 | 复现路径 → 验证 → 确认后改 |
| 2 | @Docs / @Web | 官方文档进上下文 | `@Docs` + 版本号 + 限定 `@Folder` |
| 3 | Background Agent | 长任务后台跑 | 分支/范围/验收写死，小 PR 可 review |
| 4 | Git/PR 边界 | 可合并的小步提交 | 限定 add 路径 + PR 模板 + NOOP 条件 |
| 5 | 快捷键进阶 | 选区进 Chat、快开 Agent | `Ctrl+Shift+L`、`Ctrl+I`、自定义绑定 |
