# Git 速查手册（快速入门）

## Git 和 GitHub

在使用 GitHub 向协会提交代码之前，务必阅读此 Wiki, 并学习基本的 Git 操作指令（理解常用功能如add, commit, pull, push, fetch等）

对于 CLI 使用有问题的，可以尝试 GitHub Desktop 或 Git Kraken 等 GUI 客户端

## 推荐视频

[![](https://i0.hdslb.com/bfs/archive/7f3faf4b7601037099e92d7b5abca2905daef67a.jpg@672w_378h_1c_!web-search-common-cover.avif)](https://www.bilibili.com/video/BV1Hkr7YYEh8)

## 基础概念

| 名称 | 说明 |
|------|------|
| 仓库（Repo） | 存放代码和历史记录的地方 |
| 工作区（Working Directory） | 当前编辑的文件目录 |
| 暂存区（Staging Area） | 临时保存准备提交的文件 |
| 提交（Commit） | 保存暂存区内容到历史记录 |
| 分支（Branch） | 并行开发的独立线路 |


## 仓库操作

| 功能 | 命令 |
|------|------|
| 初始化仓库 | `git init` |
| 克隆远程仓库 | `git clone <url>` |
| 查看状态 | `git status` |
| 查看修改内容 | `git diff` |
| 查看暂存区修改 | `git diff --staged` |


## 添加与提交

| 功能 | 命令 |
|------|------|
| 添加文件到暂存区 | `git add <file>` |
| 添加所有修改 | `git add .` |
| 提交修改 | `git commit -m "feat(scope): description"` |
| 修改上次提交 | `git commit --amend` |

<!-- > 建议使用 [Conventional Commit 风格](#8-提交规范示例) -->


## 查看历史

| 功能 | 命令 |
|------|------|
| 查看提交记录 | `git log` |
| 精简日志 | `git log --oneline` |
| 图形化查看分支 | `git log --graph --all` |
| 查看某文件历史 | `git log -- <file>` |


## 分支操作

| 功能 | 命令 |
|------|------|
| 查看分支 | `git branch` |
| 创建分支 | `git branch <name>` |
| 切换分支 | `git checkout <name>` / `git switch <name>` |
| 创建并切换分支 | `git checkout -b <name>` / `git switch -c <name>` |
| 合并分支 | `git merge <branch>` |
| 删除分支 | `git branch -d <branch>` |


## 远程操作

| 功能 | 命令 |
|------|------|
| 查看远程仓库 | `git remote -v` |
| 添加远程仓库 | `git remote add origin <url>` |
| 推送分支 | `git push origin <branch>` |
| 拉取分支 | `git pull origin <branch>` |


## 回退与撤销

| 功能 | 命令 |
|------|------|
| 撤销工作区修改 | `git restore <file>` |
| 撤销暂存区修改 | `git restore --staged <file>` |
| 回退到某次提交（保留工作区） | `git reset --soft <commit>` |
| 回退到某次提交（丢弃工作区修改） | `git reset --hard <commit>` |
| 回滚某次提交 | `git revert <commit>` |


## 提交规范示例

格式：

```
<type>(<scope>): <subject>
```

常用 type：

| 类型 | 说明 |
|------|------|
| feat | 新功能 |
| fix | 修复 bug |
| docs | 文档修改 |
| style | 格式/空格修改 |
| refactor | 重构代码 |
| perf | 性能优化 |
| test | 测试相关 |
| build | 构建/依赖修改 |
| ci | CI/CD 配置 |
| chore | 杂项 |
| revert | 回滚提交 |

示例：

```
feat(auth): add login with JWT
fix(api): correct user endpoint response
docs(readme): update installation instructions
```

