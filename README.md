# hello-git

我的第一个 GitHub 仓库。用来跑通 Git 的完整流程。

## 我在这个仓库里验证了什么

- [x] 安装 Git（2.56.1）+ 配置身份
- [x] 生成并绑定 SSH 密钥（ed25519）
- [x] `init` → `add` → `commit` → `push` 全流程
- [ ] 第一次 pull request
- [ ] 用 GitHub Pages 挂一个页面

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `git status` | 看现在什么状态（最该反复敲的） |
| `git diff` | 看改了哪几行 |
| `git add .` | 把改动放进暂存区 |
| `git commit -m "说明"` | 存一个版本 |
| `git log --oneline` | 看历史 |
| `git push` | 推到 GitHub |
| `git pull` | 拉取别人的更新 |

## 三条要理解的概念

1. **工作区 → 暂存区 → 仓库**：`add` 进暂存区，`commit` 进仓库，`push` 上远程。
2. **分支**：一条独立的时间线，改坏了不影响 `main`。
3. **提交历史是共享的**：所以永远不要对公共分支 `push --force`。

## 我现在是谁

GitHub: [@Wking140726](https://github.com/Wking140726)
