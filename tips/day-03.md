# Cursor 技巧专栏 · Day 3

> 主题：Debug 模式、@Docs/@Web、Background Agent、Git/PR 工作流、快捷键进阶

---

## 1. Debug 模式：先复现、再证据、后补丁

**适用场景**：bug 能复现但根因不明；Agent 连续「猜修」越改越乱。

**操作步骤**
1. 切换到 **Debug** 模式（或提示里写明「按 systematic debugging：先假设再验证」）。
2. 第一条消息写清：**复现步骤**、**期望 vs 实际**、**相关 `@File`/`@Code`**。
3. 要求 Agent **先列 2–3 个假设**，用最小实验（日志/断点/单测）逐个排除，再动生产代码。
4. 修复后要求：**为何是这个根因** + **如何防止回归**（补一条测试或断言）。

**例子**：「`POST /api/orders` 偶发 500，仅高并发时出现」→ `@Code createOrder` + `@File order-service.ts` + 复现命令 `pnpm test orders --runInBand` 对比 `--maxWorkers=4`。Debug 模式先加临时日志确认 race 在库存扣减，再改，而不是直接改 retry 逻辑。

---

## 2. @Docs + @Web：官方答案优先于模型记忆

**适用场景**：框架 API 刚变、版本敏感（Next.js 15/16、AI SDK）、或需要查第三方文档。

**操作步骤**
1. 输入 `@Docs`，选已索引文档（如 Next.js、React）；没有则 `@Web` 并贴官方 URL。
2. 提示里写**版本号**与**禁用过时写法**：「按 @Docs 中 Next.js 16 的 cache 写法，不要用 unstable_cache」。
3. 大段文档只 `@` 相关章节路径或页面，别整站 `@Codebase` 替代。
4. 让 Agent **引用文档结论**再写代码，减少 hallucinated API。

**例子**：升级 `next.config` 的 `experimental` 项 → `@Docs Next.js` + 「查 PPR / cacheComponents 配置项，只改 config，不动业务组件」。比裸问「怎么开 PPR」少一轮返工。

---

## 3. Background / Cloud Agent：关盖继续跑

**适用场景**：跨多文件重构、跑全量测试、定时 Automation——不需要你盯着聊天窗口。

**操作步骤**
1. 任务描述写成**可无人值守的工单**：目标、范围、验收命令、禁止项（「不改无关文件」「不要开 PR 除非测试绿」）。
2. 用 **Background Agent** 或 **Cloud Agent** 投递；分支名/工作区规则按团队约定写清。
3. 模板里加 **NOOP 条件**：「无 failing test 则只输出摘要，不提交」。
4. 回来后先看 **diff 摘要 + CI/终端结果**，再局部 `@` 追问，而不是从头复述项目。

**例子**：cron 每日 1:00——「若 `pnpm lint` 有 error，仅修报错文件；无 error 回复 NOOP」。Cloud Agent 在 `cursor/fix-lint-xxx` 分支提交，你早上只看 PR 或 `git log -1`。

---

## 4. Git/PR 工作流：把「合并标准」写进提示

**适用场景**：希望 Agent 不只改代码，还要**小步提交、写 message、开 PR、贴验收说明**。

**操作步骤**
1. 在 User Rules 或当次提示写明：**commit 粒度**（一功能一 commit）、**message 格式**（conventional commits）、**是否 push/开 PR**。
2. 要求 PR 描述含：**改了什么 / 为什么 / 怎么验**（命令 + 路由），方便 Reviewer 与 Bugbot。
3. 大任务拆 commit：「先 types，再实现，再测试」——每步通过后再 `git commit`。
4. 明确边界：「只推到 `feature/xxx`，不要 force push main」。

**例子**：「修登录 redirect 循环。验收：`pnpm test auth` + Browser 登录后应到 `/dashboard`。通过后：commit `fix(auth): break redirect loop when session expired`，push `feature/fix-auth-redirect`，开 PR 标题同 commit，描述贴测试命令。」

---

## 5. 快捷键进阶：少点鼠标，稳在流里

**适用场景**：高频切换文件、接受补全、在 Chat 与编辑器间来回——鼠标打断思路。

**操作步骤**
1. **Tab**：接受 Copilot/补全；**Esc** 拒绝；多候选时用快捷键翻页（设置里查 `editor.action.inlineSuggest` 绑定）。
2. **Cmd/Ctrl + P**：快速打开文件；**Cmd/Ctrl + Shift + O**：文件内符号跳转——配合 `@Code` 前先自己定位更快。
3. **Cmd/Ctrl + L**：聚焦 Chat；**Cmd/Ctrl + I**：Agent/Composer——同一任务别混用两个面板以免上下文分裂。
4. **Alt + Click / Cmd/Ctrl + D**：多光标批量改局部变量，改完再交给 Agent 扫漏网文件。
5. **Cmd/Ctrl + `**：切终端，与「让 Agent 跑命令」提示配合，自己也能秒开复现。

**例子**：在 `UserForm.tsx` 把 `userName` 重命名为 `displayName`——`Cmd+D` 选中同词多光标改局部 → `Cmd+L` 问 Agent：「`@Folder src/features/user` 里是否还有 `userName` 引用，列清单并改测试」。

---

## 速查卡

| # | 技巧 | 一句话 | 关键动作 |
|---|------|--------|----------|
| 1 | Debug 证据链 | 先假设再验证，后补丁 | Debug 模式 + 复现步骤 + 最小实验 |
| 2 | @Docs/@Web | 官方文档进上下文 | `@Docs` 选版本 + 禁用过时 API |
| 3 | Background Agent | 关盖跑工单 | 验收/NOOP/禁止项写进模板 |
| 4 | Git/PR 标准 | 合并可 review | commit 粒度 + PR 描述含验收命令 |
| 5 | 快捷键进阶 | 手不离键盘 | Tab 补全、`P`/`L`/`I`、多光标 + Agent 扫尾 |
