# Git 从入门到精通 · 完整系统学习笔记与全关卡实操手册

> 本文档整理自 `d:\self_project\gitskill_pratice` 仓库的 7 关全流程实战记录（环境：Windows PowerShell 5.1 + Git 2.51.2），涵盖 **前置核心原理 → 日常开发高频指令大全 → 7 大关全套子任务与逐条命令复盘 → 避坑与团队黄金法则**。

---

## 第一部分：前置核心知识讲解

在敲任何命令之前，先建立下面 **6 个核心心智模型**，后续所有命令（哪怕看起来很复杂）都能靠这几个模型直接推演出来，无需死记硬背。

### 1. Git 的“三个工作区域”
Git 管理代码不是简单的“保存覆盖”，而是严格划分了三个区域：

```text
┌───────────────────┐    git add     ┌────────────────────┐   git commit   ┌─────────────────────────┐
│  工作区            │ ─────────────▶ │  暂存区             │ ─────────────▶ │  本地版本库              │
│ (Working Tree)    │                │ (Staging / Index)  │                │ (Repository / .git)     │
│ 硬盘上直接编辑的文件 │ ◀───────────── │ 准备打包提交的购物车 │ ◀───────────── │ 已定格的永久历史快照      │
└───────────────────┘  git restore   └────────────────────┘  git restore   └─────────────────────────┘
                                                              --staged
```

- **工作区（Working Directory）**：你在文件夹和编辑器里直接看到、修改的文件。
- **暂存区（Staging Area / Index）**：下一次提交的“候车室 / 购物车”。它的核心价值是让你把一次零散修改的 5 个文件，精准拆分成逻辑清晰的多条提交。
- **本地版本库（Repository / `.git`）**：已经被拍成永久快照的历史提交（Commit）集合。
- **关键认知**：
  - `git commit` **只打包暂存区里的快照**，工作区里修改了但没重新 `git add` 的内容不会被提交。
  - 同一个文件可以**同时**出现在暂存区（旧修改）和工作区（新修改）里。

### 2. Commit 的不可变性与哈希链（为什么 Commit ID 会变？）
- Git 里的每一个 Commit 一旦生成就是**不可变**的。
- 它的 40 位唯一编号（SHA-1 Commit ID，常用前 7 位）由 **“父提交 ID + 文件内容快照 + 提交信息 + 作者与时间”** 共同计算得出，像区块链一样环环相扣。
- 因此，任何“修改提交说明（`--amend`）”或“更换父提交（`rebase` / `cherry-pick`）”的操作，本质上都不是修改原提交，而是**生成一条全新 Commit ID 的新提交**，并把分支指针挪到新提交上。

### 3. `.git/` 底层内核：3 种对象 + 2 种纯文本指针
Git 底层本质是一个内容寻址的键值数据库，结构非常朴素：

```text
.git/HEAD（纯文本便利贴 1）
  └── 写着: "ref: refs/heads/main"    ← 表示当前正处于 main 分支

.git/refs/heads/main（纯文本便利贴 2，仅 41 字节）
  └── 写着: "3ff006e..."              ← 分支本质只是一个指向某 Commit 的可移动指针

Commit 对象 3ff006e（快递单）
  ├── parent: bd5a86c...              ← 指向上一条 Commit，串联起整条历史
  ├── author / committer / message
  └── tree: 152e737...                ← 指向本次快照的根目录清单

Tree 对象 152e737（文件夹目录清单）
  ├── config.txt   ──▶ Blob 9ff9b17... （只存纯文本内容 "timeout=30"，不存文件名）
  ├── README.md    ──▶ Blob 0d7c89e...
  └── app.txt      ──▶ Blob a31707a...
```

- **Blob**：只存文件的纯内容（两份内容一样的文件不管叫什么名，Git 只存一份 Blob）。
- **Tree**：相当于文件夹，记录“文件名 → Blob 或子 Tree 哈希”的映射。
- **Commit**：拍快照的快递单，绑定 Tree、父 Commit 和提交元数据。
- **分支（Branch）**：根本不是复制文件夹，而是 `.git/refs/heads/` 下一个 41 字节的小文件，每次新提交时指针自动向前移动一格。
- **HEAD**：指向“当前所在的分支”（在 `bisect` 或直接切到某 Commit ID 时，会出现“游离 HEAD / detached HEAD”，即直接指向某个 Commit）。

### 4. 裸仓库（Bare Repository）与远程仓库
- **普通仓库**：包含“工作区代码文件” + 隐藏的“`.git/` 版本库”。
- **裸仓库（`git init --bare`）**：**把 `.git/` 单独拎出来，去掉工作区**。里面没有项目源码文件，只有 `HEAD`、`objects`、`refs`、`config` 等内部数据。
- **为什么 GitHub / GitLab 服务器必须是裸仓库？** 如果服务器有工作区，他人 `push` 会导致服务器历史指针和工作区文件脱节甚至覆盖未提交文件，因此 Git 默认拒绝向普通仓库当前检出的分支推送。裸仓库像纯粹的“代码邮局 / 公共金库”，习惯以 `.git` 结尾。
- **远程追踪分支（如 `origin/main`）**：存在你**本地**，是你上次联网（`fetch`/`pull`/`push`）时记下的“远端指针书签”，不会在断网或远端更新时自动变化。

### 5. 标签（Tag）vs 分支 vs Commit ID
| 概念 | 形象比喻 | 是否随新提交移动 | 典型用途 |
| :--- | :--- | :---: | :--- |
| **Commit ID**（`553e418`） | 经纬度坐标 | 否 | 精确唯一标识，但不易记忆 |
| **分支**（`main`） | 可移动的进度书签 | **是** | 持续开发一条功能线 |
| **标签**（`v1.0.0`） | 钉死在墙上的里程碑 | **否** | 发版定格（Release）、CI/CD 自动部署、老版本热修起点 |

- **轻量标签**（`git tag v1.0.0`）：仅贴别名，无元数据，适合个人临时标记。
- **附注标签**（`git tag -a v1.0.0 -m "..."`）：生成独立标签对象，记录打标人、时间与发版说明，**正式发版一律用 `-a`**。

### 6. 配置层级与优先级
Git 配置分三级，优先级从高到低为：
1. `--local`（当前仓库 `.git/config`，适合区分公司/个人邮箱、项目专属别名）
2. `--global`（当前用户 `~/.gitconfig`，通用用户名、邮箱、默认编辑器、全局别名）
3. `--system`（系统级，全机所有用户生效）

---

## 第二部分：日常开发高频常用指令大全

覆盖普通开发者日常 99% 的工作场景，按业务流分类，随时可查。

### 1. 初始化、克隆与配置
| 指令 | 作用说明 | 常用备注 |
| :--- | :--- | :--- |
| `git init -b main` | 在当前目录初始化仓库，指定默认分支为 `main` | 不加 `-b` 可能默认为 `master` |
| `git clone <URL> [目录名]` | 克隆远程仓库到本地 | 自动绑定 `origin` 并设置默认分支追踪 |
| `git config --global user.name "你的名字"` | 设置全局提交作者名 | 首次装 Git 必配 |
| `git config --global user.email "邮箱"` | 设置全局提交邮箱 | 公司项目可用 `--local` 单独覆盖 |
| `git config --list --show-origin` | 查看所有生效配置及其来源文件路径 | 排查配置冲突神器 |
| `git config --global init.defaultBranch main` | 设置以后 `git init` 默认主分支为 `main` | 一次配置永久省心 |
| `git config --global core.editor "code --wait"` | 设置默认编辑器为 VS Code | `rebase -i` 等交互操作会打开 VS Code |

### 2. 日常修改、暂存、对比与提交
| 指令 | 作用说明 | 常用备注 |
| :--- | :--- | :--- |
| `git status` | 查看当前分支、暂存区、工作区和未跟踪文件状态 | 敲得最多的诊断命令，`git status -s` 为精简版 |
| `git add <文件1> <文件2>` | 将指定文件的当前快照放入暂存区 | 推荐按逻辑精准挑选文件 |
| `git add .` | 将当前目录及子目录所有修改/新增放入暂存区 | 用前先 `git status` 确认无垃圾文件 |
| `git add -u` | 只暂存**已被追踪文件**的修改与删除（不含未跟踪新文件） | 避免误加临时新文件 |
| `git add -p [文件]` | 交互式按代码块（hunk）挑选部分修改加入暂存区 | 一个文件改了两件事时拆提交的神器 |
| `git diff` | 查看**工作区 vs 暂存区**的具体代码行差异 | 还没 `add` 的改动 |
| `git diff --staged` | 查看**暂存区 vs 最新提交 (HEAD)** 的差异 | 准备 `commit` 前的最终复核 |
| `git diff <分支A>..<分支B>` | 对比两个分支或两个提交之间的差异 | 提 PR 前自查常用 |
| `git commit -m "type: 说明"` | 把暂存区内容生成一条新提交 | 推荐遵循约定式提交：`feat:` / `fix:` / `docs:` / `chore:` / `refactor:` |
| `git commit --amend -m "新说明"` | 原地修改最近一次提交的说明（也可补加已暂存文件） | **仅限未 push 到公共分支的本地提交** |
| `git commit --amend --no-edit` | 把刚 `add` 进暂存区的漏网修改悄悄补进上次提交 | 保持上次提交信息不变 |
| `git rm <文件>` | 从工作区和暂存区同时删除文件 | `git rm --cached <文件>` 只取消追踪但保留本地文件（适合误提交了 `.env`/日志后补救） |
| `git mv <旧名> <新名>` | 重命名或移动文件并自动暂存 | 等价于重命名后 `git add` |

### 3. 历史日志与代码溯源
| 指令 | 作用说明 | 常用备注 |
| :--- | :--- | :--- |
| `git log --oneline -n 10` | 单行精简查看最近 10 条提交 | 日常最常用 |
| `git log --oneline --graph --decorate --all` | 图形化查看所有分支与标签的完整分叉合并图谱 | 强烈建议配成别名 `git lg` |
| `git log --stat -n 5` | 查看最近 5 次提交分别改了哪些文件及增删行数 | 快速扫视改动范围 |
| `git log -p -n 2` | 查看最近 2 次提交的完整代码补丁（diff） | 细看提交内容 |
| `git log -S "关键词"` | 在整个提交历史中搜索新增或删除过某段代码的提交 | 查“这段逻辑是什么时候被删/改的” |
| `git show <CommitID>` | 查看指定提交的作者、说明与完整代码改动 | `git show --stat <ID>` 只看文件列表 |
| `git show <CommitID>:<文件路径>` | 查看某个历史版本时该文件的完整内容 | 不必切换分支即可偷看老代码 |
| `git blame <文件>` | 逐行显示该文件每一行最后是谁、在哪个提交改的 | 定位上下文/找对应负责人（`-L 10,30` 只看 10~30 行） |

### 4. 撤销、回退与清理（后悔药全家桶）
| 指令 | 作用说明 | 常用备注 |
| :--- | :--- | :--- |
| `git restore <文件>` | 丢弃工作区修改，还原为暂存区/上次提交状态 | **高危**：未提交的修改无法恢复 |
| `git restore --staged <文件>` | 把文件从暂存区撤回工作区（保留代码改动） | 反悔 `git add` 专用 |
| `git reset --soft HEAD~1` | 撤回最近 1 次提交，改动留在**暂存区（绿色）** | 合并提交、重新写提交说明 |
| `git reset HEAD~1`（默认 `--mixed`） | 撤回最近 1 次提交，改动留在**工作区（红色）** | 拆分成多次重新 `add` |
| `git reset --hard HEAD~1` | **三区彻底倒流**，撤回提交并抹掉工作区改动 | 高危，未提交内容会永久丢失（已提交的可用 `reflog` 救） |
| `git revert <CommitID>` | 新增一条反向提交来抵消指定提交的改动 | **已 push 到共享分支的唯一安全回滚方式**（加 `--no-edit` 跳过编辑器） |
| `git clean -nd` | 预览将被删除的未跟踪文件和目录（演习不真删） | 清理构建残留前务必先 `-n` 预览 |
| `git clean -fd` | 强制删除所有未跟踪文件和目录 | 不可逆，慎用 |

### 5. 分支管理、合并与暂存现场（`stash`）
| 指令 | 作用说明 | 常用备注 |
| :--- | :--- | :--- |
| `git branch` / `git branch -a` | 查看本地分支 / 查看本地+远程所有分支 | `git branch -vv` 可查看各分支绑定的上游追踪关系 |
| `git switch <分支名>` | 切换到已有分支 | 现代 Git 推荐命令 |
| `git switch -c <新分支名> [起点]` | 基于当前提交（或指定分支/Tag）创建并切换新分支 | 例如 `git switch -c hotfix/v1.0.1 v1.0.0` |
| `git branch -m <新分支名>` | 重命名当前分支 | 写错分支名时随时改 |
| `git branch -d <分支名>` | 安全删除**已合并**的本地分支 | 未合并时会贴心拦截 |
| `git branch -D <分支名>` | 强制删除本地分支（无论是否合并） | 误删了可立刻用 `reflog` 救回 |
| `git merge <分支名>` | 将目标分支合并进当前分支 | 无分叉时默认 Fast-forward |
| `git merge --no-ff <分支名>` | 禁用快进，强制产生 Merge Commit 保留特性分支轨迹 | 团队规范常用（可加 `--no-edit`） |
| `git merge --abort` | 合并冲突中放弃本次合并，一键还原现场 | 逃生按钮 |
| `git stash push -u -m "说明"` | 把当前工作区修改 + 未跟踪新文件（`-u`）暂存进储物柜 | 临时切分支修紧急 Bug 救星 |
| `git stash list` | 查看储物柜里所有暂存记录 | 按 `stash@{0}`、`stash@{1}` 编号 |
| `git stash pop` | 恢复最近一条暂存并从储物柜删除 | 恢复指定项：`git stash pop stash@{1}` |
| `git stash apply` | 恢复最近一条暂存，但**保留**储物柜备份 | 适合多分支复用同一批临时改动 |
| `git stash drop stash@{0}` | 删除指定一条暂存记录 | `git stash clear` 清空全部 |

### 6. 远程仓库协作与 Tag 发版
| 指令 | 作用说明 | 常用备注 |
| :--- | :--- | :--- |
| `git remote -v` | 查看所有已绑定的远程仓库别名与地址 | 默认叫 `origin` |
| `git remote add origin <URL>` | 绑定新的远程仓库地址 | |
| `git remote remove origin` | 解绑远程仓库（同时清理本地远程追踪分支） | |
| `git remote set-url origin <新URL>` | 修改远程仓库地址（如 HTTPS 换 SSH） | |
| `git fetch origin` | 只拉取远端最新提交更新本地 `origin/*` 书签，不动工作区 | `git fetch --prune` 同时清理远端已删分支的残留引用 |
| `git pull` | 拉取远端并自动 `merge` | 默认可能产生分叉 Merge Commit |
| `git pull --rebase` | 拉取远端并把本地未推提交 `rebase` 到远端最新提交后 | 保持笔直提交历史，推荐优先使用 |
| `git push -u origin <分支名>` | 首次推送新分支并绑定上游追踪关系 | 绑定后以后直接 `git push` |
| `git push` | 将当前分支推送到已绑定的上游远程分支 | 被拒 `fetch first` 时先 `pull --rebase` |
| `git push --force-with-lease` | 安全强推（仅当远端无人抢先提交时才允许覆盖） | 仅用于**个人私有特性分支**做过 `rebase -i` 后推送；严禁对 `main` 使用 |
| `git push origin --delete <分支名>` | 删除远程分支 | |
| `git tag -a v1.0.0 -m "说明"` | 给当前提交打附注发版标签 | 正式发版必加 `-a` |
| `git tag -n` | 列出所有标签及说明 | `git show v1.0.0` 看详情 |
| `git push origin v1.0.0` | 推送单个标签到远端 | `git push origin --tags` 推送所有本地标签 |
| `git tag -d v1.0.0` / `git push origin --delete v1.0.0` | 删除本地标签 / 删除远端标签 | |

### 7. 进阶整理、移植、急救与高阶工具
| 指令 | 作用说明 | 常用备注 |
| :--- | :--- | :--- |
| `git rebase <目标分支>` | 将当前分支的提交整体平移重放到目标分支最新提交之后 | 切勿对已推送共享分支执行 |
| `git rebase -i HEAD~N` | 交互式整理最近 N 条提交（合并/改说明/重排/删除） | 指令：`pick` / `reword` / `fixup` / `squash` / `drop` |
| `git rebase --continue` / `--abort` | 解决变基冲突后继续 / 放弃变基回到起点 | |
| `git cherry-pick <CommitID>` | 精准摘取单个提交应用到当前分支 | 冲突时可 `git cherry-pick --abort` |
| `git reflog` | 查看本地 HEAD 全部移动历史（黑匣子） | 找回 `reset --hard` 或 `branch -D` 丢失提交的终极神器 |
| `git bisect start / bad / good / reset` | 二分查找精准定位引入 Bug 的第一条提交 | 排查结束务必 `git bisect reset` |
| `git worktree add <路径> <分支>` | 在新目录同时检出另一分支，共享同一 `.git` 数据库 | `list` 查看，`remove <路径>` 安全移除 |
| `git config --global alias.lg "..."` | 配置常用长命令的快捷别名 | 例如 `git lg` |
| `git cat-file -p <对象>` | 解剖查看 `.git/objects/` 底层 Commit / Tree / Blob 内容 | PowerShell 下 `'HEAD^{tree}'` 需加单引号 |

---

## 第三部分：7 大关全流程实战完整复盘（含全部子任务与命令）

以下完整保留我们在 `d:\self_project\gitskill_pratice` 一步步通关的全部关卡流程、每一步子任务、逐条指令、观察现象以及问答复盘。

---

### 第 1 关：筑基与核心三区流转

#### 子任务 1.1：初始化仓库并查看配置来源
```powershell
# 1. 初始化默认分支为 main 的仓库
git init -b main

# 2. 查看所有生效配置及其来源文件（理解 local > global > system 层级）
git config --list --show-origin
```

#### 子任务 1.2：创建文件并配置 `.gitignore`
在根目录创建以下 4 个文件：
- `README.md`：`# Git Practice`
- `app.txt`：`v1: init`
- `debug.log`：`temp log`（用于验证被忽略）
- `.gitignore`：`*.log`

运行 `git status` 检查工作区状态。
- **本步亲历的 Windows 经典踩坑**：若在 Windows CMD 中使用 `echo "*.log" > .gitignore`，CMD 会把双引号原样写进 `.gitignore`（变成 `"*.log"`），导致 `debug.log` **未能被忽略**，依然出现在 `Untracked files` 中！在 PowerShell 中应使用 `Set-Content .gitignore '*.log'` 或直接用编辑器保存纯文本。

#### 子任务 1.3：精选暂存，完成第 1 次提交
```powershell
# 只暂存 .gitignore 和 README.md，先不暂存 app.txt
git add .gitignore README.md
git commit -m "chore: init repo with gitignore and readme"
```

#### 子任务 1.4：体验“同一文件同时存在于工作区与暂存区”
```powershell
# 1. 把 app.txt 加入暂存区
git add app.txt

# 2. 先不 commit！手动或用命令给 app.txt 追加第二行 "v2: draft"
# 3. 依次观察三区状态与差异：
git status         # app.txt 同时出现在绿色(暂存区)和红色(工作区)两处！
git diff           # 工作区 vs 暂存区：显示新增 +"v2: draft"
git diff --staged  # 暂存区 vs 最新提交：显示新增文件 +"v1: init"
```
- **核心思考题复盘**：如果此时直接执行 `git commit`，提交进版本库的 `app.txt` **不会**包含 `v2: draft`。因为 `git commit` 只提交暂存区里的快照（即上次 `git add` 那一刻拍下的 `v1: init`）。

---

### 第 2 关：时空穿梭与后悔药

#### 第 2 关（上）：`restore` 与 `commit --amend`

##### 子任务 2.1：修复 `.gitignore` 引号问题
```powershell
Set-Content .gitignore '*.log'
git status
# 观察：debug.log 立刻从 Untracked files 中消失
```

##### 子任务 2.2：亲眼验证 `commit` 只提交暂存区
```powershell
# 不重新 git add app.txt，直接提交
git commit -m "feat: add app v1"
git show --stat
git status
# 观察：本次提交只有 v1: init，工作区中的 v2: draft 仍留在未暂存区
```

##### 子任务 2.3：提交修好的 `.gitignore`
```powershell
git add .gitignore
git commit -m "fix: remove quotes"
```

##### 子任务 2.4：演练 `git restore` 两级反悔
```powershell
# 先把 app.txt 的 v2: draft 加进暂存区
git add app.txt

# 后悔药 ①：从暂存区撤回工作区（代码改动保留）
git restore --staged app.txt
git status

# 后悔药 ②：彻底丢弃工作区改动，还原成上次提交的样子（注意：丢弃后不可找回）
git restore app.txt
git status
```

##### 子任务 2.5：原地改写最近一次提交说明（`commit --amend`）
```powershell
# 1. 记录改写前的最新 Commit ID（本实战中为 b422390）
git log --oneline

# 2. 原地修改提交信息
git commit --amend -m "fix: fix gitignore pattern to ignore log files"

# 3. 再次查看日志（本实战中 ID 变为全新的 1017c56）
git log --oneline
```
- **核心结论**：`commit --amend` 并非修改原提交，而是**用新信息重新生成一个新 Commit（新 ID）并把指针挪过去**，因此**只对未推送到公共分支的本地提交使用**。

---

#### 第 2 关（下）：`reset` 三模式 vs `revert`

##### 子任务 2.6：制造 2 条测试提交
```powershell
Add-Content app.txt "v2: feature A"
git add app.txt
git commit -m "feat: add feature A"

Add-Content app.txt "v3: bad bug"
git add app.txt
git commit -m "feat: add bad bug"

git log --oneline -n 4
```

##### 子任务 2.7：依次体验 `reset` 的三种力度
```powershell
# ① --soft：撤回提交，改动保留在暂存区（绿色），文件内容仍在
git reset --soft HEAD~1
git status
git commit -m "feat: add bad bug"

# ② --mixed（默认可省）：撤回提交并退出暂存区，改动保留在工作区（红色），文件内容仍在
git reset HEAD~1
git status
git add app.txt
git commit -m "feat: add bad bug"

# ③ --hard：三区同时回退，工作区里的 v3: bad bug 直接消失！
git reset --hard HEAD~1
git status
Get-Content app.txt
```

##### 子任务 2.8：体验团队公共分支安全回滚 `git revert`
```powershell
# 新增一条反向提交抵消 "feat: add feature A"（--no-edit 直接使用默认提交说明）
git revert HEAD --no-edit

# 观察日志（历史向前多了一条 Revert 提交）和文件内容（feature A 已被撤回）
git log --oneline -n 5
Get-Content app.txt
```
- **实战判断题复盘**：如果 Bug 提交已经 `push` 到团队共享 `main` 分支且同事已拉取，**必须用 `git revert` 而不是 `git reset --hard`**。原因有二：① 保留完整历史记录便于后续审计与复盘；② 不改写已有历史（只向前追加新提交），避免破坏同事本地历史导致分叉和强推灾难。

---

### 第 3 关：分支模型、合并策略、冲突解决与 `stash`

#### 第 3 关（上）：Fast-forward 与 3-way Merge 冲突实战

##### 子任务 3.1：体验 Fast-forward（快进合并）
```powershell
# 1. 创建并切换到 feat/login 分支
git switch -c feat/login

# 2. 新增文件并提交
Set-Content login.txt "login module v1"
git add login.txt
git commit -m "feat: add login module"

# 3. 切回 main 并合并（观察输出 Fast-forward：仅移动指针，无新合并提交）
git switch main
git merge feat/login

# 4. 安全删除已合并分支
git branch -d feat/login
```

##### 子任务 3.2：故意制造分支分叉与合并冲突
```powershell
# 1. 创建 feat/ui 并修改 app.txt 第 1 行
git switch -c feat/ui
Set-Content app.txt "v1: UI dark mode"
git add app.txt
git commit -m "feat: update app for UI dark mode"

# 2. 切回 main，同样修改 app.txt 第 1 行
git switch main
Set-Content app.txt "v1: hotfix security"
git add app.txt
git commit -m "fix: security hotfix on main"

# 3. 查看 Y 字形分支分叉图
git log --oneline --graph --all

# 4. 在 main 上合并 feat/ui —— 触发 CONFLICT (content)！
git merge feat/ui
```

##### 子任务 3.3：亲手解决 Merge Conflict
打开 `app.txt` 看到冲突标记：
```text
<<<<<<< HEAD
v1: hotfix security
=======
v1: UI dark mode
>>>>>>> feat/ui
```
手工整合内容并**删干净三行冲突标记**后完成提交：
```powershell
Set-Content app.txt "v1: hotfix security + UI dark mode"
git add app.txt
git commit --no-edit

# 查看带闭环钻石结构的 Merge Commit 图谱
git log --oneline --graph --all
```
> 逃生按钮：合并中途想放弃冲突解决，随时运行 `git merge --abort`。

---

#### 第 3 关（下）：`--no-ff` 与临时切活神器 `git stash`

##### 子任务 3.4：清理旧分支，体验 `--no-ff` 保留特性分支轨迹
```powershell
# 1. 删除已合并的 feat/ui
git branch -d feat/ui

# 2. 创建 feat/profile 并提交
git switch -c feat/profile
Set-Content profile.txt "profile v1"
git add profile.txt
git commit -m "feat: add user profile"

# 3. 切回 main，使用 --no-ff 合并（即使可快进，也强制生成 Merge Commit 留痕）
git switch main
git merge --no-ff feat/profile --no-edit
git branch -d feat/profile
git log --oneline --graph -n 6
```

##### 子任务 3.5：演练 `git stash` 紧急切活（带 `-u` 保存新文件）
```powershell
# 1. 在 feat/pay 上制造“写了一半”的现场（既有修改又有未跟踪新文件，不 add 不 commit）
git switch -c feat/pay
Add-Content app.txt "v2: pay wip"
Set-Content pay_draft.txt "draft code"
git status

# 2. 紧急切活！用 -u 把改动和未跟踪新文件一起存进储物柜
git stash push -u -m "pay feature half done"
git status
git stash list

# 3. 切回 main 完成紧急文档修复
git switch main
Add-Content README.md "hotfix: update docs"
git add README.md
git commit -m "docs: urgent readme fix"

# 4. 切回 feat/pay 弹出恢复现场（pop = 恢复并删除记录；apply = 恢复但留副本）
git switch feat/pay
git stash pop
git status
git stash list
```

---

### 第 4 关：本地模拟远程仓库与双人团队协作

#### 第 4 关（上）：裸仓库、`remote`、`push -u` 与 Tag 发版

##### 子任务 4.1：收尾 `feat/pay` 并忽略本地沙盒目录
```powershell
# 1. 在 feat/pay 提交支付半成品
git add app.txt pay_draft.txt
git commit -m "feat: add pay draft"

# 2. 切回 main，把本地模拟目录 .git-lab/ 加入 .gitignore
git switch main
Add-Content .gitignore ".git-lab/"
git add .gitignore
git commit -m "chore: ignore local git-lab sandbox"
```

##### 子任务 4.2：创建本地裸仓库并关联为 `origin`
```powershell
# 1. 创建默认分支为 main 的裸仓库（模拟 GitHub/GitLab 服务器）
git init --bare -b main .git-lab/remote.git

# 2. 关联远程仓库地址并命名为 origin
git remote add origin d:/self_project/gitskill_pratice/.git-lab/remote.git

# 3. 查看绑定结果（顺手可 ls .git-lab/remote.git 观察裸仓库无工作区的特点）
git remote -v
ls .git-lab/remote.git
```

##### 子任务 4.3：首次推送并绑定上游追踪分支（`-u`）
```powershell
# -u (--set-upstream) 绑定本地 main <-> 远端 origin/main
git push -u origin main

# 查看本地与远程追踪分支（可见 remotes/origin/main，且远端没有未推送的 feat/pay）
git branch -a
```
- **常见问题解答**：新建分支后直接敲 `git push` 提示 `has no upstream branch` 时，执行 `git push -u origin <分支名>` 即可完成推送并建立绑定。

##### 子任务 4.4：打附注发版标签（`v1.0.0`）并推送
```powershell
# 1. 打附注标签（记录作者、时间、说明）
git tag -a v1.0.0 -m "Release version 1.0.0"

# 2. 单独推送标签（普通 git push 默认不推标签！）
git push origin v1.0.0

# 3. 查看标签列表、详情与带装饰的历史日志
git tag -n
git show v1.0.0
git log --oneline --decorate -n 4
```
> 扩展用法：以后需要基于老版本热修，执行 `git switch -c hotfix/v1.0.1 v1.0.0`；删除本地/远端标签分别为 `git tag -d v1.0.0` 和 `git push origin --delete v1.0.0`。

##### 附：本关亲历的“操作顺序出错无损复原”实战记录
如果在操作过程中提交错了分支或写错提交信息，并提前建了 `origin` 和 `.git-lab`，可用以下 3 条命令 100% 无损回到上一个干净节点：
```powershell
git reset HEAD~1                      # 撤回误提交，保留改动在工作区
git remote remove origin              # 解绑 origin 并自动清理 remotes/origin/*
Remove-Item -Recurse -Force .git-lab  # 清理临时裸仓库目录
```

---

#### 第 4 关（下）：克隆“同事电脑”、推送被拒与 `fetch` / `pull --rebase`

##### 子任务 4.5：扮演同事 Bob 克隆项目并抢先推送
```powershell
# 1. 克隆远端裸仓库到 .git-lab/teammate 模拟同事电脑
git clone d:/self_project/gitskill_pratice/.git-lab/remote.git .git-lab/teammate

# 2. 进入同事仓库，用 --local 配置 Bob 的身份，写代码并推送
Push-Location .git-lab/teammate
git config --local user.name "Bob"
git config --local user.email "bob@example.com"
Set-Content teammate.txt "hello from teammate Bob"
git add teammate.txt
git commit -m "feat: teammate adds teammate.txt"
git push

# 3. 返回自己的主项目根目录
Pop-Location
```

##### 子任务 4.6：本地提交并触发经典推送被拒（`fetch first`）
```powershell
git status
Set-Content my_work.txt "my local work"
git add my_work.txt
git commit -m "feat: add my local work"

# 尝试推送 —— 触发 ! [rejected] main -> main (fetch first)
git push
```

##### 子任务 4.7：用 `git fetch` 冷静观察分叉
```powershell
# 仅同步远端状态到 origin/main，不改动本地工作区和分支
git fetch origin

# 观察 main 和 origin/main 从 553e418 形成的分叉
git log --oneline --graph --all -n 6
```

##### 子任务 4.8：用 `git pull --rebase` 消除分叉并推送
```powershell
# 将本地未推提交平移重放到 Bob 提交之后，保持历史成直线
git pull --rebase

# 再次看图谱：分叉消失变成笔直一条线！
git log --oneline --graph --all -n 6

# 推送成功！
git push
```
- **深度思考复盘**：`pull --rebase` 后，`feat: add my local work` 的 ID 从 `cf1f7b2` 变成了 `7460da3`，因为它的父提交从 `553e418` 换成了 Bob 的 `b070e05`。因为旧提交 `cf1f7b2` 从未推送过（只有本地知道），改写它是 **100% 安全**的。

---

### 第 5 关：改写历史（`rebase -i`）与精准摘桃（`cherry-pick`）

#### 子任务 5.1：在特性分支制造 3 条零碎提交
```powershell
git switch -c feat/search

Set-Content search.txt "step 1: skeleton"
git add search.txt
git commit -m "feat: add search"

Add-Content search.txt "step 2: fix typo"
git add search.txt
git commit -m "wip: fix typo"

Add-Content search.txt "step 3: complete"
git add search.txt
git commit -m "wip: finish search"

git log --oneline -n 4
```

#### 子任务 5.2：用 `git rebase -i HEAD~3` 将 3 条压成 1 条干净提交
```powershell
git rebase -i HEAD~3
```
1. 在弹出的编辑器（VS Code）中，将待办列表修改为：
   ```text
   pick   <id1> feat: add search
   fixup  <id2> wip: fix typo
   squash <id3> wip: finish search
   ```
   - `pick`：保留 ｜ `fixup`：并入上一条并丢弃说明 ｜ `squash`：并入上一条并重写总说明 ｜ `reword`：只改说明 ｜ `drop`：删除。
2. 保存（`Ctrl+S`）并关闭标签页（`Ctrl+W`）。
3. 在第二次弹出的提交信息编辑器里，整合为一句专业说明：
   ```text
   feat: implement complete search module
   ```
   再次保存并关闭标签页。
4. 验证结果（3 条变 1 条，但 3 行代码全在）：
   ```powershell
   git log --oneline -n 4
   Get-Content search.txt
   ```
> 逃生按钮：变基中途搞乱随时 `git rebase --abort`。

#### 子任务 5.3：演练 `git cherry-pick` 精准摘桃
```powershell
# 1. 在 feat/search 上提交一条独立的紧急配置修复
Set-Content config.txt "timeout=30"
git add config.txt
git commit -m "fix: add critical timeout config"

# 2. 查看并记下该提交的 7 位 Commit ID（本实战中为 05c67e3）
git log --oneline -n 2

# 3. 切回 main，仅把这一条提交摘过来（不带走未完成的 search.txt！）
git switch main
git cherry-pick <CommitID>

# 4. 验证 main 上多了 config.txt（生成新 ID bd5a86c）且没有 search.txt
git log --oneline -n 3
ls
```

---

### 第 6 关：事故急救（`reflog`）与高效排错（`bisect`）

#### 子任务 6.1：事故急救 ① —— 强删未合并分支并复活
```powershell
# 1. 尝试温和删除 -d（Git 检测到未合并，贴心拦截）
git branch -d feat/pay

# 2. 模拟手滑使用大写 -D 强删分支
git branch -D feat/pay
git branch -a

# 3. 翻开黑匣子 reflog 搜索包含 pay 的记录，找回 "feat: add pay draft" 的 Commit ID
git reflog | Select-String "pay"

# 4. 原地复活分支！
git branch feat/pay <CommitID>
git branch -a
```

#### 子任务 6.2：事故急救 ② —— 误用 `reset --hard` 抹掉代码并复活
```powershell
# 1. 模拟在 main 上手滑 reset --hard 抹掉了 config.txt 提交
git reset --hard HEAD~1
ls
git log --oneline -n 3

# 2. 查最近 5 条 reflog，找到 reset 之前的 Commit（通常是 HEAD@{1} 或对应 7 位 ID）
git reflog -n 5

# 3. 满血复活 config.txt！
git reset --hard HEAD@{1}
ls
git log --oneline -n 3
```

#### 子任务 6.3：高效排错 —— 用 `git bisect` 二分法揪出 Bug 提交
```powershell
# 1. 建实验分支并制造 5 个连续版本（v1/v2 正常，v3 开始混入 BUG）
git switch -c exp/bisect

Set-Content calc.txt "OK: v1"
git add calc.txt; git commit -m "build: calc v1"

Set-Content calc.txt "OK: v2"
git add calc.txt; git commit -m "build: calc v2"

Set-Content calc.txt "BUG: broken in v3"
git add calc.txt; git commit -m "build: calc v3"

Set-Content calc.txt "BUG: broken in v3 + v4"
git add calc.txt; git commit -m "build: calc v4"

Set-Content calc.txt "BUG: broken in v3 + v4 + v5"
git add calc.txt; git commit -m "build: calc v5"

# 2. 启动二分查找：标记当前版本(HEAD)坏、4 个提交前(HEAD~4，即 v1)好
git bisect start
git bisect bad
git bisect good HEAD~4
```
接下来重复以下循环（只需 2~3 步）：
```powershell
Get-Content calc.txt
# 如果显示 BUG... → 运行：git bisect bad
# 如果显示 OK...  → 运行：git bisect good
# 直到 Git 正式打印：xxxxxxx is the first bad commit (build: calc v3)
```
排查完毕后**务必退出二分模式**并切回 `main`：
```powershell
git bisect reset
git switch main
```
> 进阶自动定位：`git bisect run <测试命令>`（如 `git bisect run npm test`），测试返回 0 视为 good、非 0 视为 bad，全自动无人值守定位真凶。

---

### 第 7 关：底层内核揭秘（`.git/`）与三大高阶神器

#### 子任务 7.1：亲手解剖 `.git/` 内核对象与指针
```powershell
# 1. 查看 HEAD 指针内容（ref: refs/heads/main）
Get-Content .git/HEAD

# 2. 查看 main 分支指针内容（40 位 Commit ID）
Get-Content .git/refs/heads/main

# 3. 解剖当前 Commit 对象（看到 tree、parent、author 与提交说明）
git cat-file -p HEAD

# 4. 解剖 Commit 指向的根目录 Tree 对象（PowerShell 中花括号必须加单引号！）
git cat-file -p 'HEAD^{tree}'

# 5. 解剖指定文件对应的 Blob 纯内容
git cat-file -p HEAD:config.txt
```

#### 子任务 7.2：高阶神器 ① —— `git worktree`（项目多开分身）
无需 `stash` 和来回切分支，让电脑同时在不同目录打开两个分支，共享同一 `.git` 历史库：
```powershell
# 1. 把 feat/search 同步检出到 .git-lab/wt-search 目录
git worktree add .git-lab/wt-search feat/search

# 2. 查看当前所有工作树
git worktree list

# 3. 验证两个目录互不干扰（主目录有 config.txt，分身目录有 search.txt）
ls .git-lab/wt-search

# 4. 使用完毕用标准命令安全移除临时工作树（勿直接暴力删文件夹）
git worktree remove .git-lab/wt-search
git worktree list
```

#### 子任务 7.3：高阶神器 ② & ③ —— 效率别名 `alias` 与提交安检门 `hooks`
```powershell
# 1. 配置图形化日志快捷别名 git lg（全机通用可将 --local 换成 --global）
git config --local alias.lg "log --oneline --graph --decorate --all"
git lg -n 10

# 2. 写入 commit-msg 钩子脚本（强制要求提交说明含英文冒号 ":"，纯 LF 换行防 Windows 报错）
[IO.File]::WriteAllText("$PWD\.git\hooks\commit-msg", "#!/bin/sh`ngrep -q ':' `"`$1`" || { echo 'BLOCKED: commit message must contain colon (e.g. feat: xxx)'; exit 1; }`n")

# 3. 故意提交一条不规范的消息（不含冒号）—— 验证钩子成功拦截！
Add-Content README.md "hook test"
git add README.md
git commit -m "bad message without colon"

# 4. 改成规范格式再次提交 —— 钩子放行通过！
git commit -m "docs: verify commit-msg git hook"
```

---

## 第四部分：实战避坑清单与团队协作黄金法则

### 6 大实战避坑清单
1. **Windows CMD `echo` 引号坑**：CMD 里 `echo "*.log" > .gitignore` 会把引号写进文件导致忽略规则失效；请用编辑器或 PowerShell `Set-Content .gitignore '*.log'`。
2. **PowerShell 花括号语法坑**：`HEAD^{tree}`、`HEAD@{1}` 在 PowerShell 中容易被解析为脚本块，稳妥写法一律加单引号：`'HEAD^{tree}'`、`'HEAD@{1}'`。
3. **Windows Git Hook 换行符坑**：`.git/hooks/*` 由 Git Bash 运行，必须保存为 **UTF-8（无 BOM）+ LF 换行**，否则 `#!/bin/sh\r` 会报错。
4. **`git stash` 漏掉新文件坑**：默认 `git stash` 不存未跟踪新文件，养成统一敲 `git stash push -u -m "说明"` 的习惯。
5. **分支与 Tag 推送分离坑**：新分支首次推要 `git push -u origin <分支>`；Tag 不会随普通 `git push` 上传，发版必须 `git push origin <Tag名>`。
6. **什么代码 `reflog` 也救不回来？**：**从未 `add`/`commit` 过**、直接被 `git restore <文件>` 或系统删除的工作区改动无法通过 `reflog` 找回；动手清工作区前务必三思。

### 团队协作 4 条黄金法则
1. **公共分支禁改历史**：绝不对已经推送到 `main` / `develop` 等多人共享分支的提交做 `commit --amend`、`reset` 或 `rebase`；线上撤回一律用 **`git revert`**。
2. **个人未推提交大胆整理**：提交 PR 前，善用 `git rebase -i` 把零碎的 `wip` / `fix typo` 整理成逻辑清晰、信息规范的提交，再 `git pull --rebase` 同步远端最新进度。
3. **小步提交、一提交一件事**：善用暂存区和 `git add -p`，避免把 10 个无关改动塞进一个巨型提交，既方便 Code Review，也方便日后 `revert`、`cherry-pick` 和 `bisect`。
4. **遇事不慌三件套**：合并/变基/摘桃搞乱了 → 先用 `--abort`；提交或分支误删了 → 先查 `git reflog`；不知道当前处于什么状态 → 永远先敲 `git status` 和 `git lg -n 10`。
