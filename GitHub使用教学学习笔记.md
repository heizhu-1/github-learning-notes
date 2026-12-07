# GitHub 使用教学学习笔记

> 适用对象：Git / GitHub 初学者，以及需要独立完成个人项目或团队协作的人  
> 学习目标：掌握仓库、提交、分支、Pull Request、代码审查和常见问题处理  
> 建议学习方式：先跟着操作，再用最后一章的练习独立完成一次完整流程

---

## 1. 先建立正确认识

### 1.1 Git 和 GitHub 不是同一个东西

| 名称 | 作用 |
| --- | --- |
| Git | 本地版本控制工具，记录每次代码或文件变化 |
| GitHub | 基于 Git 的在线协作平台，用于托管仓库、审查代码和项目管理 |
| GitHub Desktop | GitHub 的图形化客户端，适合不想频繁使用命令的人 |

一句话理解：

- **Git 负责“记录变化”**。
- **GitHub 负责“在线托管和协作”**。
- 即使没有 GitHub，也可以使用 Git；没有 Git 的基本概念，GitHub 协作会很难理解。

### 1.2 GitHub 的核心概念

| 概念 | 含义 | 类比 |
| --- | --- | --- |
| Repository（仓库） | 一个项目及其全部历史和协作信息 | 项目资料柜 |
| Commit（提交） | 一次有说明的版本快照 | 游戏存档 |
| Branch（分支） | 从某个版本分开开发的工作线 | 平行草稿 |
| Remote（远程仓库） | 托管在 GitHub 等平台上的仓库 | 云端副本 |
| Pull Request（PR） | 请求把某个分支的修改合并到目标分支 | 提交一份修改申请 |
| Review（审查） | 其他人检查并评论 PR | 审稿 |
| Issue | 记录任务、缺陷、需求或讨论 | 项目待办卡 |
| Fork | 复制别人的仓库到自己的账号下 | 取得独立副本 |
| Release | 给项目某个稳定版本做打包和说明 | 正式版发布 |
| Actions | GitHub 提供的自动化构建、测试和部署能力 | 自动流水线 |

### 1.3 需要记住的协作原则

1. 一个提交只解决一个清晰、完整的问题。
2. 开始工作前先同步远程仓库。
3. 新功能尽量在独立分支开发。
4. 通过 Pull Request 合并，让修改可审查、可追踪。
5. 不提交密码、密钥、令牌、身份证件、客户数据等敏感信息。
6. 已推送且多人使用的历史不要随意改写。

---

## 2. 准备工作

### 2.1 安装和检查 Git

从 [Git 官方网站](https://git-scm.com/downloads) 下载并安装 Git。安装完成后，在 PowerShell 中检查：

```powershell
git --version
```

看到类似 `git version 2.x.x` 即表示安装成功。

### 2.2 设置提交身份

提交记录会显示姓名和邮箱，因此首次使用 Git 时要配置：

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的GitHub邮箱"
git config --global init.defaultBranch main
```

检查配置：

```powershell
git config --global --list
```

注意：这里的邮箱最好与 GitHub 账号一致。如果希望隐藏私人邮箱，可在 GitHub 的邮箱设置中使用 GitHub 提供的 `no-reply` 邮箱。

### 2.3 创建 GitHub 账号

1. 打开 [GitHub](https://github.com/) 并注册账号。
2. 使用一个自己能长期管理的邮箱。
3. 设置强密码，并开启双重身份验证（2FA）。
4. 完善头像、用户名和个人简介；用户名也会出现在仓库地址和协作记录中。

用户名一旦被大量引用，再修改会比较麻烦，因此要慎重选择。

### 2.4 选择认证方式

从命令行连接 GitHub 时，常见方式是 SSH 或 HTTPS。

| 方式 | 特点 | 推荐场景 |
| --- | --- | --- |
| HTTPS + GitHub CLI | 登录时通过浏览器授权，管理较方便 | 新手、Windows 用户 |
| SSH | 配置一次密钥后可长期使用 | 经常使用命令行 |
| HTTPS + Personal Access Token | 用令牌代替密码 | 自动化或无法使用浏览器授权时 |

GitHub 不再接受账号密码直接作为 Git 操作的认证凭据，不能把登录密码反复粘贴到终端。

#### 方式 A：使用 GitHub CLI（推荐新手）

安装 GitHub CLI 后执行：

```powershell
gh auth login
```

跟随提示选择 `GitHub.com`、`HTTPS`，再选择通过浏览器登录。之后可以使用 Git 和 `gh` 命令访问仓库。

#### 方式 B：使用 SSH

1. 生成密钥时使用自己的 GitHub 邮箱：

```powershell
ssh-keygen -t ed25519 -C "你的GitHub邮箱"
```

2. 按提示保存密钥。可以为密钥设置口令，提高安全性。
3. 查看公钥并复制完整内容：

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

4. 在 GitHub 的 `Settings → SSH and GPG keys → New SSH key` 中添加公钥。
5. 测试连接：

```powershell
ssh -T git@github.com
```

第一次连接时，确认提示中的 GitHub 主机指纹后再接受。成功时会看到类似 `Hi 用户名! You've successfully authenticated`。

**只上传公钥，绝不要泄露私钥。** 私钥文件通常是 `id_ed25519`，文件名末尾没有 `.pub`。

---

## 3. 第一次把项目放到 GitHub

### 3.1 认识 GitHub 上的第一次创建

在 GitHub 页面右上角选择 **New repository**，然后填写：

- `Repository name`：仓库名称，建议使用英文、数字和短横线。
- `Description`：一句话说明项目用途，可选。
- `Public / Private`：公开或私有。
- `Add a README file`：是否自动创建说明文件。
- `.gitignore`：选择项目语言对应的忽略规则。
- `License`：公开项目应明确使用哪种许可证。

如果准备从本地已有项目上传，建议创建 GitHub 仓库时**不要**同时初始化 README、`.gitignore` 或 License，避免首次推送时产生无关的远程提交。可以先在本地创建这些文件，再一起提交。

### 3.2 场景 A：已有本地项目，上传到新仓库

假设项目位于 `C:\Projects\my-app`：

```powershell
cd C:\Projects\my-app
git init -b main
git status
```

添加项目说明和忽略规则，例如创建 `README.md` 与 `.gitignore`，然后提交：

```powershell
git add .
git commit -m "chore: initialize project"
```

在 GitHub 创建空仓库后，复制仓库地址并添加远程仓库：

```powershell
git remote add origin https://github.com/你的用户名/my-app.git
git remote -v
git push -u origin main
```

`-u` 会把本地 `main` 与远程 `origin/main` 关联起来，以后通常直接执行 `git push` 或 `git pull` 即可。

如果使用 SSH，地址形如：

```text
git@github.com:你的用户名/my-app.git
```

### 3.3 场景 B：先在 GitHub 创建，再下载到本地

先在 GitHub 新建带 README 的仓库，然后在本地选择目录并克隆：

```powershell
cd C:\Projects
git clone https://github.com/你的用户名/my-app.git
cd my-app
```

克隆会自动完成三件事：下载文件和历史、添加名为 `origin` 的远程仓库、检出默认分支。

### 3.4 检查首次上传结果

```powershell
git status
git branch -vv
git remote -v
git log --oneline --decorate -5
```

应确认：

1. 工作区没有意外遗漏的文件。
2. 当前分支已跟踪远程分支。
3. 远程仓库地址正确。
4. GitHub 网页上能看到刚才的提交和文件。

---

## 4. 日常开发的标准流程

### 4.1 一个完整流程

```powershell
# 1. 进入仓库并同步主分支
git switch main
git pull --ff-only

# 2. 创建独立功能分支
git switch -c feature/login-validation

# 3. 修改文件后检查变化
git status
git diff

# 4. 暂存并提交
git add 文件路径
git commit -m "feat: add login validation"

# 5. 推送分支
git push -u origin feature/login-validation
```

随后在 GitHub 页面创建 Pull Request，请求将该分支合并到 `main`。

### 4.2 `git add`、`git commit`、`git push` 的区别

| 命令 | 作用 |
| --- | --- |
| `git add` | 把选中的变化放入暂存区，准备下一次提交 |
| `git commit` | 把暂存区内容记录成本地版本 |
| `git push` | 把本地提交上传到远程仓库 |

提交只发生在本地；完成 `commit` 并不代表 GitHub 已经收到修改。

### 4.3 常用的查看命令

```powershell
git status
git diff
git diff --staged
git log --oneline --graph --decorate --all
git show 提交ID
git remote -v
git branch -vv
```

每天养成先看 `git status` 的习惯，可以显著减少误提交和误覆盖。

### 4.4 写清楚的提交信息

推荐格式：

```text
类型: 简短说明
```

常见类型：

| 类型 | 用途 | 示例 |
| --- | --- | --- |
| `feat` | 新功能 | `feat: add password reset` |
| `fix` | 修复缺陷 | `fix: handle empty response` |
| `docs` | 文档 | `docs: update installation guide` |
| `refactor` | 重构，不改变外部行为 | `refactor: extract validation helper` |
| `test` | 测试 | `test: cover expired token case` |
| `chore` | 工具、依赖、杂项 | `chore: upgrade dependencies` |

好的提交信息说明“做了什么”，必要时在正文补充“为什么”。避免 `update`、`fix bug`、`final` 这类无法判断内容的说明。

---

## 5. 分支与同步

### 5.1 分支的意义

`main` 应尽量保持可发布、稳定。开发新功能时从 `main` 创建独立分支，完成后再通过 PR 合并。

常用分支命名：

```text
feature/user-profile
fix/login-error
docs/update-readme
chore/update-dependencies
```

### 5.2 常用分支命令

```powershell
git branch
git branch -a
git switch main
git switch -c feature/user-profile
git switch feature/user-profile
git merge feature/user-profile
git branch -d feature/user-profile
```

`git switch` 比旧命令 `git checkout` 更清楚地表达“切换分支”。新版 Git 推荐优先使用 `git switch`。

### 5.3 `fetch`、`pull`、`push`

| 命令 | 作用 |
| --- | --- |
| `git fetch` | 获取远程更新，但不修改当前工作区 |
| `git pull` | 获取远程更新并合并或变基到当前分支 |
| `git push` | 上传本地提交 |

希望先观察远程变化再决定如何合并时：

```powershell
git fetch origin
git log --oneline --graph HEAD..origin/main
git merge origin/main
```

### 5.4 合并与变基

- `merge`：保留分支结构，历史更完整。
- `rebase`：把当前分支的提交接到另一个基线上，历史更平直。

原则：

1. 个人功能分支可以根据团队规范使用 rebase 整理历史。
2. 多人共享的分支不要随意 rebase。
3. 已经推送并被他人使用的历史，不要擅自强推改写。

---

## 6. Pull Request 完整教学

### 6.1 创建 PR 前

1. 确认修改在独立分支上。
2. 本地运行测试或至少完成手工验证。
3. 检查是否误加入临时文件、密钥、构建产物。
4. 同步目标分支并解决冲突。
5. 再推送最新提交。

### 6.2 创建 PR

在 GitHub 仓库页面选择 **Pull requests → New pull request**：

- `base`：准备接收修改的分支，通常是 `main`。
- `compare`：包含修改的功能分支。
- `title`：清楚说明这次修改。
- `description`：说明背景、修改内容、验证方式和风险。

推荐模板：

```markdown
## 做了什么

- 增加登录表单校验
- 补充错误提示

## 为什么

避免空密码和非法邮箱被提交。

## 如何验证

- [ ] `npm test` 通过
- [ ] 手工验证空邮箱提示
- [ ] 手工验证非法邮箱提示

## 关联 Issue

Closes #12
```

不必强求使用 `Closes #12`；只有确实在 PR 合并后应关闭对应 Issue 时再使用。

### 6.3 Draft PR

修改还未完成、但希望提前获得反馈时，可以创建 **Draft Pull Request**。准备好后点击 **Ready for review**。

### 6.4 代码审查

审查者可能：

- 直接评论某一行。
- 提出修改建议。
- 请求变更（Request changes）。
- 批准（Approve）。

作者应逐条回应评论。代码修改后继续向同一分支提交并推送，PR 会自动更新。

### 6.5 选择合并方式

| 方式 | 结果 | 适合情况 |
| --- | --- | --- |
| Create a merge commit | 保留分支和合并历史 | 希望完整保留开发脉络 |
| Squash and merge | 整个 PR 压成一个提交 | 功能分支提交较多，希望主分支简洁 |
| Rebase and merge | 将提交逐个接到目标分支，不产生合并提交 | 团队偏好线性历史 |

具体选哪一种应遵循团队规范。同一仓库通常保持一致的合并策略。

### 6.6 合并后清理

合并完成后：

```powershell
git switch main
git pull --ff-only
git branch -d feature/login-validation
git push origin --delete feature/login-validation
```

如果 GitHub 已自动删除远程分支，最后一条命令可能提示分支不存在，这是正常现象。

---

## 7. 冲突处理

### 7.1 为什么会产生冲突

两个分支修改了同一文件的同一区域，Git 无法自动判断应保留哪一处，就会产生冲突。

### 7.2 处理步骤

1. 查看冲突文件：

```powershell
git status
```

2. 打开冲突文件，会看到类似标记：

```text
<<<<<<< HEAD
当前分支的内容
=======
要合并进来的内容
>>>>>>> feature/other
```

3. 根据真实需求保留、删除或重组内容。
4. **删除全部冲突标记**。
5. 运行测试并检查最终文件。
6. 标记为已解决并继续：

```powershell
git add 冲突文件
git commit
```

如果在 rebase 过程中出现冲突，解决后使用：

```powershell
git add 冲突文件
git rebase --continue
```

完全不想继续本次合并时，可执行：

```powershell
git merge --abort
```

rebase 中止则使用：

```powershell
git rebase --abort
```

不要为了“尽快完成”而随意选择整块保留，也不要提交仍包含 `<<<<<<<`、`=======`、`>>>>>>>` 标记的文件。

---

## 8. Issue 与项目管理

### 8.1 Issue 适合记录什么

- 缺陷报告
- 功能建议
- 文档改进
- 开发任务
- 需要团队讨论的问题

### 8.2 高质量缺陷报告

建议包含：

1. 简短明确的标题。
2. 预期结果。
3. 实际结果。
4. 复现步骤。
5. 运行环境和版本。
6. 错误日志或截图。
7. 已经尝试过的排查。

示例：

```markdown
### 问题
保存设置为空标题时，页面没有显示错误提示。

### 复现步骤
1. 打开设置页
2. 清空标题
3. 点击保存

### 预期
显示“标题不能为空”，阻止保存。

### 实际
请求成功，但列表中没有新增记录。

### 环境
Chrome 最新版 / Windows 11
```

### 8.3 Issue 的常见组织方式

- Labels：用标签区分 bug、documentation、good first issue 等。
- Assignees：指定负责人。
- Milestones：归入某个版本或阶段。
- Projects：用看板管理任务状态。
- Templates：统一缺陷和功能请求的填写格式。

---

## 9. 撤销与恢复

先判断修改处于哪个阶段，再选择对应命令。

| 目标 | 命令 | 风险 |
| --- | --- | --- |
| 放弃某个文件的未暂存修改 | `git restore 文件` | 会丢失该文件未提交修改 |
| 取消暂存但保留文件修改 | `git restore --staged 文件` | 低 |
| 修改最近一次本地提交说明 | `git commit --amend` | 会改写最近提交 |
| 用新提交撤销已公开提交 | `git revert 提交ID` | 安全，适合共享分支 |
| 撤回本地未推送提交并保留改动 | `git reset --soft HEAD~1` | 中，先确认提交确实未推送 |
| 查看误操作后的历史指针 | `git reflog` | 查询行为本身安全 |

重要原则：

1. 共享分支优先用 `git revert`，不要用重置命令改写公共历史。
2. `git restore` 会丢弃未提交修改，执行前先确认文件内容。
3. 不确定时先创建一个临时分支作为备份，再继续操作。

创建临时备份分支：

```powershell
git branch backup/before-reset
```

---

## 10. `.gitignore` 与敏感信息

### 10.1 应该忽略什么

常见内容包括：

```gitignore
# 依赖和构建产物
node_modules/
dist/
bin/

# 本地配置和密钥
.env
.env.local
*.key
*.pem

# IDE 配置
.vscode/
.idea/

# 操作系统临时文件
.DS_Store
Thumbs.db

# 日志
*.log
```

实际规则应按项目调整，不要机械照抄。例如团队共享某些 `.vscode` 配置时，可以只忽略个人设置文件。

### 10.2 文件已经被跟踪后才加入忽略

`.gitignore` 只影响尚未被 Git 跟踪的文件。已经提交过的文件需要先从索引移除：

```powershell
git rm --cached .env
git commit -m "chore: stop tracking local env file"
```

如果确实要删除工作区文件，才使用普通的 `git rm .env`。执行前要确认文件是否仍需保留。

### 10.3 密钥泄露后的正确做法

一旦密钥被提交到远程仓库，必须视为已经泄露：

1. 立即在对应平台撤销或轮换密钥。
2. 从代码中移除密钥，改用环境变量或 GitHub Secrets。
3. 如仓库公开且影响较大，再考虑清理 Git 历史。
4. 检查日志、Actions 记录、Fork 和缓存中是否仍残留。

只删除最新版本中的密钥并不安全，因为旧提交、缓存或他人 Fork 中仍可能存在。

建议提供 `.env.example` 说明需要哪些配置，但不要写入真实值：

```text
API_URL=https://example.com
API_KEY=replace-with-your-key
```

---

## 11. README、许可证与项目规范

### 11.1 README 至少应说明

```markdown
# 项目名称

一句话说明项目解决什么问题。

## 功能

## 环境要求

## 安装

## 使用

## 测试

## 目录结构

## 贡献方式

## 许可证
```

README 是访问者最先阅读的文件。至少写清楚“这是什么、怎么安装、怎么运行、如何测试”。

### 11.2 License

公开仓库不等于允许任何人任意使用。应主动选择许可证，例如 MIT、Apache-2.0 或 GPL 系列。不同许可证对商业使用、修改、分发和专利授权的要求不同，应按项目目标选择，必要时咨询专业人士。

### 11.3 常见社区文件

| 文件 | 作用 |
| --- | --- |
| `CONTRIBUTING.md` | 贡献流程、开发规范和测试要求 |
| `CODE_OF_CONDUCT.md` | 社区行为准则 |
| `SECURITY.md` | 安全问题如何私下报告 |
| `CHANGELOG.md` | 记录各版本变化 |
| Issue / PR 模板 | 统一信息填写格式 |

---

## 12. GitHub Actions 与 Pages

### 12.1 Actions 的基本结构

GitHub Actions 可以在推送、创建 PR 或定时任务时自动执行测试、构建和部署。

核心概念：

| 概念 | 含义 |
| --- | --- |
| Workflow | 一个自动化流程，放在 `.github/workflows/` |
| Event | 触发流程的事件，如 `push`、`pull_request` |
| Job | 流程中的一组任务 |
| Step | Job 中的单个步骤 |
| Runner | 执行任务的机器 |

一个最小示例：

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Run a sample check
        run: echo "Add install and test commands here"
```

落地时，应把示例中的检查替换为项目真实的“安装依赖、运行测试、构建”步骤。

### 12.2 Actions 安全习惯

1. 给 `GITHUB_TOKEN` 设置最小权限。
2. 第三方 Action 尽量固定到完整提交 SHA，避免标签被意外移动。
3. 不把密码和密钥写进工作流文件，应使用 GitHub Secrets。
4. 对来自 Fork 的 PR，要特别谨慎处理会自动执行代码和接触密钥的流程。
5. 定期更新依赖并启用 Dependabot 与安全提醒。

### 12.3 GitHub Pages

GitHub Pages 可以托管静态网站，例如项目文档、个人主页和前端静态演示。常见做法是在仓库 `Settings → Pages` 中选择发布来源，或通过 Actions 构建并部署。

适合 Pages 的内容：HTML、CSS、JavaScript、Markdown 生成的站点。需要服务端运行的后端程序不能仅靠 Pages 部署。

---

## 13. 团队协作习惯

### 13.1 提交与 PR

- PR 尽量小而集中，便于审查。
- 不把格式化整个项目与真实功能修改混在一个 PR。
- 提交前自己先阅读一遍 diff。
- PR 标题与提交说明应能被未来搜索。
- 评审意见要针对代码和行为，避免评价个人。

### 13.2 分支同步

功能分支存在时间越长，冲突概率越高。长任务应定期同步目标分支：

```powershell
git fetch origin
git switch feature/long-task
git merge origin/main
```

也可以按团队规范使用 rebase，但不要在共享分支上改写历史。

### 13.3 强推的安全边界

`git push --force` 会覆盖远程分支历史。仅在自己独占、未共享的功能分支上考虑使用，并优先使用：

```powershell
git push --force-with-lease
```

它会在远程分支已出现意外更新时拒绝覆盖。不要强推 `main` 或团队公共分支。

### 13.4 权限管理

团队仓库遵循最小权限原则，只给成员完成任务所需的访问级别。Owner / Admin 权限不应随意授予；离职、转岗或项目结束时及时移除访问权限。

---

## 14. 常见问题排查

| 现象 | 常见原因 | 处理思路 |
| --- | --- | --- |
| `Authentication failed` | 认证方式或凭据失效 | 使用 `gh auth login`、SSH 或有效的 PAT |
| `Permission denied (publickey)` | SSH 配置错误 | 检查公钥是否添加到 GitHub，测试 `ssh -T` |
| `Permission denied` | 没有仓库写权限 | 确认账号、组织权限和远程地址 |
| `Updates were rejected` | 远程分支有本地没有的提交 | 先 `git pull` 或 `fetch`，解决冲突后再推送 |
| `src refspec main does not match any` | 本地没有提交或分支名不对 | 检查 `git log` 与 `git branch` |
| `remote origin already exists` | 已经配置过远程仓库 | 检查 `git remote -v`，必要时先修正 `origin` 地址 |
| `fatal: refusing to merge unrelated histories` | 两个仓库历史互不关联 | 先确认是否真的要把两套历史合并，再按团队决定操作 |
| 提交显示错误的作者 | `user.name` / `user.email` 配置不对 | 检查局部和全局配置 |
| 文件过大导致推送失败 | 单文件超过平台限制 | 使用 Git LFS，或删除不必要的大文件 |
| PR 中显示了不想要的文件 | 文件被误提交 | 在新提交中移除，更新 PR |

查看当前配置来源：

```powershell
git config --show-origin --get-regexp "user\."
```

修正远程地址：

```powershell
git remote set-url origin 新的仓库地址
```

---

## 15. 命令速查

```powershell
# 初始化与克隆
git init -b main
git clone 仓库地址

# 查看状态和历史
git status
git diff
git diff --staged
git log --oneline --graph --decorate --all

# 暂存与提交
git add 文件
git add .
git commit -m "feat: describe change"

# 分支
git branch
git switch main
git switch -c feature/name
git merge 分支名
git branch -d 分支名

# 远程同步
git remote -v
git fetch origin
git pull --ff-only
git push -u origin 分支名

# 撤销
git restore 文件
git restore --staged 文件
git revert 提交ID
git reflog
```

---

## 16. 七天实践路线

### 第 1 天：熟悉基础

- 安装 Git，配置 `user.name` 和 `user.email`。
- 创建 GitHub 仓库并启用 2FA。
- 完成一次 `clone → 修改 → add → commit → push`。

### 第 2 天：练习本地版本控制

- 在一个普通文件夹中执行 `git init`。
- 创建至少 3 次有意义的提交。
- 用 `git log` 和 `git diff` 查看历史。

### 第 3 天：练习分支

- 新建 `feature/readme-update` 分支。
- 修改 README，提交并推送。
- 对比分支与 `main` 的差异。

### 第 4 天：完成第一个 PR

- 从功能分支向 `main` 发起 PR。
- 写清楚背景、修改和验证方式。
- 使用自己另一个账号或请朋友进行一次 Review。

### 第 5 天：练习协作与冲突

- 创建两个分支并修改同一行。
- 合并其中一个，再合并另一个，亲手解决冲突。
- 确认最终文件没有冲突标记，并提交结果。

### 第 6 天：完善项目

- 补充 README、`.gitignore` 和 License。
- 创建 Issue 范围从问题描述到完成验证。
- 检查仓库中是否有敏感信息。

### 第 7 天：加入自动化

- 创建最小 Actions 工作流。
- 让它在 PR 时运行一次检查。
- 为私有文件增加 `.env.example`，确认真实 `.env` 不会被跟踪。

---

## 17. 完成检查清单

学习结束后，应能不查教程完成以下任务：

- [ ] 区分离线 Git 提交与在线 GitHub 仓库。
- [ ] 创建仓库，正确配置远程地址。
- [ ] 使用功能分支完成开发。
- [ ] 写清楚的提交信息和 PR 说明。
- [ ] 阅读 diff，避免提交无关文件。
- [ ] 处理一次普通合并冲突。
- [ ] 使用 Issue 记录并关闭任务。
- [ ] 配置 `.gitignore`，不提交密钥。
- [ ] 看懂一次 Actions 运行结果。
- [ ] 在遇到认证、远程分叉和误提交时知道先查什么。

---

## 18. 官方学习资料

- [GitHub 仓库快速入门](https://docs.github.com/zh/repositories/creating-and-managing-repositories/quickstart-for-repositories)
- [GitHub Hello World 教程](https://docs.github.com/zh/get-started/start-your-journey/hello-world)
- [GitHub 身份验证说明](https://docs.github.com/zh/authentication/keeping-your-account-and-data-secure/about-authentication-to-github)
- [Pull Request 文档](https://docs.github.com/zh/pull-requests)
- [GitHub Actions 文档](https://docs.github.com/zh/actions)
- [GitHub Pages 文档](https://docs.github.com/zh/pages)
- [Git 官方命令参考](https://git-scm.com/docs)

> 学习建议：真正掌握 GitHub 的关键不是背命令，而是反复完成“同步 → 分支 → 修改 → 提交 → 推送 → PR → 审查 → 合并 → 清理”这一条闭环。
