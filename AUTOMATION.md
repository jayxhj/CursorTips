# Cursor 技巧专栏 — 自动化执行说明

本文件供 **Cursor Automation（cron）** 每次运行时必读。Cloud Agent 须完整执行下列步骤，**不得仅在对话中输出而不落库**。

## 每期任务

1. 读取 `tips/INDEX.md`，确定下一期 Day 编号与待轮换主题。
2. 撰写 5 条技巧（名称、适用场景、操作步骤、具体例子），中文、简洁 actionable。
3. 写入 `tips/day-NN.md`（NN 两位数字，如 `day-03.md`）。
4. 更新 `tips/INDEX.md`：表格新增一行、记录已讲标题、更新「待轮换主题」。
5. 更新 `README.md` 阅读链接（新增当期 Day 条目）。

## Git 发布流程（必须）

**所有内容必须直接发布到 `main` 分支，不要开 PR，不要只留在 feature 分支。**

```bash
git fetch origin main
git checkout main
git pull origin main
# 若当前在其它分支且有未合并提交，先 merge 或 cherry-pick 到 main
git add tips/ README.md
git commit -m "docs(tips): add Day N Cursor tips"
git push -u origin main
```

### 验收标准

- [ ] `tips/day-NN.md` 已创建且可在 main 上访问
- [ ] `tips/INDEX.md` 已更新当期记录
- [ ] `git log origin/main -1` 包含本期 commit
- [ ] **已 `git push origin main` 成功**

## 主题轮换池（勿与 INDEX 中已讲重复）

快捷键、Agent/Ask/Plan 模式、@ 上下文、Rules/Skills、MCP、模型选择、多文件编辑、Checkpoint、终端/Browser 工具、控费、Debug 模式、@Docs/@Web、Background Agent、Git/PR 工作流

## 禁止项

- 不要改无关代码
- 不要创建 PR 代替直推 main
- 不要只在 Automation Memory 或对话里「记一笔」而不提交仓库
