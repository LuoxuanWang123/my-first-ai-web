# 练习 1.2 记录：AI 辅助 Git 与 GitHub 流程

## 仓库与链接

- 仓库：https://github.com/LuoxuanWang123/my-first-ai-web
- PR #1：https://github.com/LuoxuanWang123/my-first-ai-web/pull/1
- 可见性：公开（免费套餐下私有仓库不支持 GitHub Pages，发布前按作业允许的方式改为公开）
- 线上地址：<https://luoxuanwang123.github.io/my-first-ai-web/>

## 提交记录

| 提交 ID | 说明 |
| --- | --- |
| `cb534e9` | Initial commit（初始化仓库与 README） |
| `751b849` | Build music recommendation page（加入音乐推荐页面与 README） |
| `ab3562e` | Add reset-to-first-track button（分支上新增“回到第一首”按钮） |
| `18388db` | Merge pull request #1 from LuoxuanWang123/feature/reset-button（合并 PR） |

## 提示词 — 执行 — 检查记录

| 步骤 | 发给 AI 的提示词要点 | AI 执行的操作 | 本人检查 |
| --- | --- | --- | --- |
| 1. 建仓库并加入页面 | 在账号下创建 `my-first-ai-web` 仓库，确认公开/私有，初始化 README 并克隆到本地；加入 `index.html` 和 `README.md` | 创建仓库、克隆本地、放入页面与说明文件 | 在 GitHub Code 页面确认两个文件已出现在远端 |
| 2. 提交并推送 | 先查看 `status`、未暂存与已暂存改动及未跟踪文件，列出待提交文件；批准后暂存、提交并推送 `main` | `git add`、`git commit`、`git push -u origin main` | 远端提交 `751b849` 与本地一致，README 正常渲染 |
| 3. 分支加功能 | 从最新 `main` 切出 `feature/reset-button`，新增“回到第一首”按钮，检查后展示差异 | 创建分支、修改 `index.html` 与 `README.md`，本地提交 `ab3562e` | 查看 PR 的 Files changed：仅改动两个文件，原有“换一首”功能保留 |
| 4. 发起 PR | 从 `feature/reset-button` 向 `main` 创建 PR，先不合并 | 推送分支、创建 PR #1（Open） | 在浏览器打开 PR #1 审查改动文件 |
| 5. 审查后合并 | 已审查并批准，合并 PR，确认状态为 Merged | 以 merge commit 方式合并，合并提交 `18388db` | PR 页面状态为 Merged |
| 6. 拉回本地 | 切回 `main`，抓取远端并快进拉取合并结果 | 本地 `main` 快进到 `18388db` | 本地 `main` 与 `origin/main` 提交 ID 一致，工作区干净 |

## 本地更新证据

- 分支：`main`，与 `origin/main` 一致，无未提交改动。
- 本地与远端最新提交 ID：`18388dbc2d92beb6fbb92a3a1a5ae6fedc6d6436`。
- 本地历史：

```text
18388db Merge pull request #1 from LuoxuanWang123/feature/reset-button
ab3562e Add reset-to-first-track button
751b849 Build music recommendation page
cb534e9 Initial commit
```

## 概念解释（各一句）

- **commit（提交）**：在本地把当前改动存成一个带说明的版本存档点。
- **push（推送）**：把本地的提交上传到 GitHub 远端仓库。
- **pull（拉取）**：把远端仓库的最新版本下载下来，合并到本地当前分支。

## 备注

- AI 负责把需求转化为 Git 命令并执行；仓库可见性、改动审查、合并批准和最终核对由本人完成。
- 终端未保存 GitHub 登录凭据；分支推送、PR 创建与合并通过已认证的 GitHub 连接器完成，本地通过远端跟踪引用快进到合并提交。
