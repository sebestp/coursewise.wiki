# 5-版本控制与Git

> 本页由第五次主题授课课件《版本控制——基于 Git 的方法》轻度扩写而成。忠于原课件主题，仅做连句、补上下文、纠翻译腔、重新归纳。

## 版本控制概述

### 版本管理的作用

版本管理解决的是「文件改来改去，怎么不丢、怎么回退、怎么协作」的问题，它的作用可以概括为五点：

- **备份文件**：改动有存档，不怕误删；
- **记录历史**：每次改了什么都有据可查；
- **回到过去**：任意时刻都能回退到历史版本；
- **多端共享**：不同设备间同步同一份代码；
- **团队协作**：多人并行开发不互相覆盖。

### 版本管理工具的历史

![版本管理工具的历史](images/vcs-history.png)

**图 1：版本管理工具的历史**

版本控制系统的演进大致分三个阶段：

1. **本地版本控制系统**：早期工具（如 rcs、patch）只在本地记录文件的差异补丁，无法多人协作；
2. **集中化版本控制系统**（CVCS，Centralized Version Control Systems）：如 CVS、Subversion，所有版本集中存放在一个中央服务器，多人协作成为可能，但服务器成了单点；
3. **分布式版本控制系统**：如 Git，每个人本地都有一份完整仓库，不再依赖中央服务器。

### 三种版本控制模型

![单机式版本控制](images/vcs-local.png)

**图 2：单机式版本控制**

![集中式版本控制](images/vcs-centralized.png)

**图 3：集中式版本控制（CVCS）**

![分布式版本控制](images/vcs-distributed.png)

**图 4：分布式版本控制（DVCS）**

三种模型的区别（如图 2~图 4 所示）：

- **单机式**：本地一台机器自己记录版本，适合个人、不适合协作；
- **集中式**：所有开发者连到一个中央服务器，从服务器检出、提交回服务器；服务器一挂，所有人都没法提交；
- **分布式**：每个开发者本地都是完整仓库，可以离线提交，之后再推送到共享仓库；任何一台机器的完整副本都能恢复整个项目。

## Git 简介

### Git 简史

Git 诞生于 Linux 内核项目：

- **1991–2002 年**：Linux 内核靠提交补丁、保存归档的方式维护，效率低下；
- **2002–2005 年**：改用商业的分布式版本控制系统 BitKeeper，后因许可问题被迫停用；
- **2005 年起**：Linus Torvalds 花两周写出 Git，用于替代 BitKeeper，此后 Git 成为最流行的版本控制系统。

### Git 的目标

Git 的设计目标：

- **速度**：本地操作极快；
- **简单的设计**；
- **对非线性开发模式的强力支持**（允许上千个并行开发的分支）；
- **完全分布式**；
- **有能力高效管理类似 Linux 内核一样的超大规模项目**（速度与数据量）；
- **社区非常活跃**。

## Git 基础

### 差异比较 vs 快照

![基于差异比较的系统](images/git-diff-based.png)

**图 5：基于差异比较的系统（Git 以前的系统）**

![基于快照的系统](images/git-snapshot.png)

**图 6：基于快照的系统（Git）**

Git 与旧系统的根本区别在于「怎么记录版本」（如图 5、图 6 所示）：

- **旧系统（基于差异）**：每个版本记录的是「和上一版相比的差异」（delta），要看某个版本得从第一个版本一路叠加差异；
- **Git（基于快照）**：每次提交保存的是「所有文件的完整快照」，版本切换直接取对应快照，无需回放历史。

### Git 中文件的三种状态

![Git 中文件的三种状态](images/git-three-states.png)

**图 7：Git 中文件的三种状态**

Git 中的文件有三种状态：

| 状态 | 英文 | 含义 |
|---|---|---|
| **已提交** | committed | 该文件已安全地保存在本地数据库中 |
| **已修改** | Modified | 修改了文件，但还没有标记放入保存清单 |
| **已暂存** | staged | 把已修改的文件放进了下次提交要保存的清单中 |

### Git 的分层结构

![Git 的分层结构](images/git-layers.png)

**图 8：Git 的分层结构**

Git 的分层结构（如图 8 所示）自上而下是：**中心服务器 → 远程仓库 → 本地仓库 → 暂存区 → 工作目录**。其中工作目录是日常编辑文件的地方，暂存区是「下次提交」的候车室，本地仓库保存提交历史，远程仓库用于协作共享。

### Git 的特性

- **几乎所有的操作都在本地**：绝大多数操作只需访问本地文件和资源，不用连网。因为 Git 在本地磁盘上就保存着所有当前项目的历史更新，所以处理速度飞快；
- **时刻保持数据完整性**：保存到 Git 之前，所有数据都要进行内容的校验和（checksum）计算，并以校验和引用数据，任何改动都能被察觉。

### git 软件系统

![git 软件系统](images/git-software.png)

**图 9：git 软件系统**

![Git GUI 客户端](images/git-gui.png)

**图 10：第三方 Git GUI 客户端**

- **Git 官方**：命令行 + Git BASH、Git GUI；
- **GUI Clients（第三方）**：如 GitHub for Windows 等图形化客户端，官网提供下载列表。

### git 基本工作流程

![git 基本工作流程](images/git-workflow.png)

**图 11：git 基本工作流程**

Git 的基本工作流程（如图 11 所示）三步循环：

1. 在工作目录中修改某些文件；
2. 对修改后的文件进行快照，保存到暂存区域；
3. 提交更新，将暂存区域的文件快照永久转储到 Git 本地仓库。

## Git 配置与基本操作

### 初次运行 Git 前的配置

首次使用前用 `git config` 做基础配置：

- **用户信息**（必配，提交历史里显示是谁提交的）：

```bash
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

- **文本编辑器**、**差异分析工具**：按需配置；
- **查看配置信息**：`git config --list`。

### Git 操作速查表

| 操作 | 命令 |
|---|---|
| 克隆 / 新建仓库 | `git clone` / `git init` |
| 增加（跟踪 / 暂存）文件 | `git add` |
| 提交至本地仓库 | `git commit` |
| 从远程仓库拉取（自动合并） | `git pull` |
| 从远程仓库获取（不自动合并） | `git fetch` |
| 推送至远程仓库 | `git push` |
| 检出（切换分支/版本） | `git checkout` |

### 本地与远程

![本地与远程](images/git-local-remote.png)

**图 12：本地与远程仓库**

![完整流转](images/git-full-flow.png)

**图 13：本地与远程完整流转**

Git 同时维护「本地仓库」和「远程仓库」（如图 12、图 13 所示）：本地仓库完全离线可用，需要协作时再通过 `push` / `pull` / `fetch` 与远程仓库同步。

### 新建仓库

两种方式初始化仓库：

```bash
# 方式一：在工作目录中初始化新仓库
$ git init

# 方式二：从现有仓库克隆
$ git clone git://github.com/schacon/grit.git
```

### 查看文件状态

`git status` 查看当前文件所处状态（如图 14 所示）：

![查看文件状态](images/git-status.png)

**图 14：查看文件状态（git status）**

```bash
$ git status
# On branch master
nothing to commit (working directory clean)
```

初始仓库后，向目录拷贝一个新文件 `readme`，再查看状态会显示为 **Untracked files**（未跟踪）：

```bash
$ git status
# On branch master
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#       readme
```

### 增加（跟踪）新文件

用 `git add` 跟踪新文件，或暂存已修改的跟踪文件：

```bash
$ git add readme        # 跟踪单个文件
$ git add .             # 跟踪/暂存所有改动

$ git status
# On branch master
# Changes to be committed:
#   (use "git reset HEAD <file>..." to unstage)
#       new file:   readme
```

### 提交文件至本地仓库

![提交文件](images/git-commit-cmd.png)

**图 15：git commit 提交文件**

![git commit -a](images/git-commit-a.png)

**图 16：git commit -a 跳过暂存直接提交**

```bash
# 提交已暂存的内容
$ git commit -m "add my project files"

# -a 选项：跳过 git add，直接提交所有已跟踪文件的修改
$ git commit -a -m "add my project files"
```

### 查看提交历史

```bash
$ git clone git://github.com/schacon/simplegit-progit.git
$ git log
```

`git log` 按时间倒序列出提交历史（作者、时间、提交说明）。

### 远程仓库的使用

**查看 / 添加远程仓库：**

```bash
$ git remote                # 查看远程仓库的简短名字
origin

$ git remote -v             # 查看远程仓库地址
origin git://github.com/schacon/ticgit.git (fetch)
origin git://github.com/schacon/ticgit.git (push)

$ git remote add [shortname] [url]   # 添加远程仓库
```

**获取 / 拉取：**

| 命令 | 行为 |
|---|---|
| `git fetch [remote-name]` | 获取远程更新，**不自动合并**当前工作分支 |
| `git pull [remote-name]` | 获取远程更新，**自动合并**当前工作分支 |

**推送数据：**

项目进行到一个阶段，要同别人分享成果时，把本地仓库数据推送到远程仓库：

```bash
$ git push [remote-name] [branch-name]
$ git push origin master
```

### 打标签

给某个提交打上易记的标签（如发布版本号）：

```bash
$ git tag gold
```

## 提交原理与分支

### 提交（commit）的原理

![一次提交的结构](images/git-commit-structure.png)

**图 17：一次提交的结构**

![多次提交后的结构](images/git-commits-chain.png)

**图 18：多次提交后的链式结构**

一次提交由三层对象组成（如图 17 所示）：**commit 对象**（记录 tree、作者、提交者、说明）→ **tree 对象**（记录目录与文件对应关系）→ **blob 对象**（文件内容）。多次提交后，每个 commit 指向它的父提交，形成一条链（如图 18 所示）。

### 分支原理

![分支原理](images/git-branch-principle.png)

**图 19：分支原理**

分支的本质，就是**一个指向 commit 对象的可变指针**——分支其实就是「从某个提交对象往回看的历史」。创建分支只是新建一个指针，几乎零成本。

### 分支管理

**创建分支**（如图 20 所示）：

![创建分支](images/git-branch-create.png)

**图 20：创建分支**

```bash
$ git branch testing
```

**切换分支**（如图 21、图 22 所示）：

![切换分支](images/git-branch-checkout.png)

**图 21：切换分支**

![HEAD 指针](images/git-head-pointer.png)

**图 22：HEAD 指针**

```bash
$ git checkout testing
```

`HEAD` 是一个指向「你正在工作中的本地分支」的特殊指针，`checkout` 切换分支就是移动 HEAD。

**在新分支下提交**（如图 23、图 24 所示）：

![在新分支提交](images/git-branch-commit.png)

**图 23：在新分支下提交**

![切回 master](images/git-branch-master.png)

**图 24：切回 master 分支**

```bash
$ git commit -a -m 'made a change'
$ git checkout master
```

**分支的发展**（如图 25 所示）：两个分支各自向前提交，就会「分叉」（diverge）。

![分支分叉](images/git-branch-diverge.png)

**图 25：分支分叉**

### 为什么要使用分支？

典型应用场景：开发某个网站时，为实现某个新需求创建一个分支，在这个分支上开展工作。假设此时突然接到电话说有个严重问题需紧急修补，可以这样处理：

1. 返回到已发布到生产服务器的分支；
2. 为这次紧急修补建立一个新分支，在它上面修复问题；
3. 测试通过后，合并回生产分支，发布；
4. 切回原来开发新需求的分支继续工作。

### 分支开发流程：一个 hotfix 实例

下面用一个「开发新需求 + 紧急修补缺陷」的完整例子演示分支的用法。

**① 开发正常进行中**（如图 26 所示）：当前在 iss53 分支上开发新需求。

![开发正常进行中](images/git-iss53-start.png)

**图 26：开发正常进行中**

**② 创建并切换到 iss53 分支**（如图 27 所示）：

![创建 iss53 分支](images/git-iss53-create.png)

**图 27：创建并切换到 iss53 分支**

```bash
$ git checkout -b iss53
```

**③ 在 iss53 上若干次提交**（如图 28 所示）：

![iss53 提交](images/git-iss53-commits.png)

**图 28：iss53 分支上的若干次提交**

**④ 紧急电话：切回 master 并创建 hotfix 分支**（如图 29 所示）：

![创建 hotfix 分支](images/git-hotfix-create.png)

**图 29：切回 master、创建 hotfix 分支**

```bash
$ git checkout master
$ git checkout -b hotfix
```

**⑤ 「快进」合并 hotfix**（如图 30 所示）：hotfix 直接指向 master 的前方，合并时 master 指针直接前移，无需新提交。

![快进合并](images/git-ff-merge.png)

**图 30：「快进」合并 hotfix**

```bash
$ git checkout master
$ git merge hotfix
```

**⑥ 删除 hotfix 分支**（如图 31 所示）：

![删除分支](images/git-delete-branch.png)

**图 31：删除 hotfix 分支**

```bash
$ git branch -d hotfix
```

**⑦ 切回 iss53 继续开发**：

```bash
$ git checkout iss53
```

**⑧ 合并 iss53 分支**（如图 32、图 33 所示）：这次合并因为两个分支已经分叉，Git 会做一次三方合并，生成一个「合并提交」。

![合并 iss53](images/git-merge-iss53.png)

**图 32：合并 iss53 分支**

![合并提交](images/git-merge-commit.png)

**图 33：合并产生新提交**

```bash
$ git checkout master
$ git merge iss53
```

### 利用分支进行开发的流程

![分支开发流程](images/git-branch-dev-flow.png)

**图 34：利用分支进行开发的流程**

常用三种长期分支（如图 34 所示）：

| 分支 | 用途 |
|---|---|
| **master** | 最稳定的代码，部署到生产系统 |
| **develop** | 用于稳定性测试 |
| **topic** | 特性开发，包括实现功能、修改缺陷 |

## 分支策略

### 工作流水线

![工作流水线](images/git-pipeline.png)

**图 35：工作流水线**

典型流水线：`master`（稳定发布）← `develop`（稳定性测试）← `topic`（特性开发），代码从 topic 逐步合并到 develop、再合并到 master。

### 远程仓库协作场景

以一个 5 人小组开发 `demoscm` 项目为例：

- **项目经理**：在 git@osc 平台创建 master、develop、topic 分支（develop 的父分支是 master，topic 的父分支是 develop）；
- **小组成员**：从远程 clone 完整历史 → 本地跟踪 develop 和 topic → 在 topic 上开发（如新增 a.txt）→ 发现 topic 有问题时新建 iss1 分支修复 bug；
- **管理员**：pull 团队成员更新 → 对 topic 最新代码评审 → 确认无误后合并远程 topic 与 develop → 通知团队获取最新项目。

### Git Flow

![Git Flow 分支策略](images/git-flow-model.png)

**图 36：Git Flow 分支策略**

Git Flow 定义了两类分支：

- **长期分支**：`Master`（永远是版本发布状态）、`Develop`（集成分支）；
- **协助分支**：`Feature Branch`（新功能）、`Release Branch`（发布准备）、`Hotfix Branch`（紧急修复）。

### GitHub Flow

![GitHub Flow](images/github-flow.png)

**图 37：GitHub Flow**

GitHub Flow 更简单：只有一个长期分支 `master`，且 master 上的代码永远是可发布状态（通常设置 protected 保护，只有有权限的人才能推送）。有新功能时，从 master 检出新分支开发，完成后提 Pull Request 合并回 master。

### 其它分支模式

![其它分支模式](images/gitlab-flow.png)

**图 38：其它分支模式（GitLab Flow / 主干开发）**

- **GitLab Flow**：在 GitHub Flow 基础上引入环境分支（如 staging、production），代码按环境逐级推进；
- **主干开发**：所有人直接向主干提交，配合短生命周期分支与频繁集成。

## 课程实践

### 课程项目源代码托管

课程项目托管在 `git.oschina.net` 或 `www.github.com`，要求：注册账号、登记仓库地址。

### 课程实践（1）：团队 git 规范

1. 确定配置主管；
2. 配置主管汇集最新版本代码；
3. 配置主管新建本地仓库；
4. 配置主管新建 develop 分支；
5. 配置主管新建 topic 分支（可用每个成员姓名简称）；
6. 配置主管将本地仓库推送至远程仓库；
7. 各成员克隆仓库；
8. 各成员在自己分支中工作。

### 课程实践（2）：个人 git 规范

- 凡是代码，都需要提交到仓库；
- 至少每天提交一次远程仓库；
- 提交请认真编写提交日志；
- 凡是展示代码，都要在远程仓库中展示；
- 凡是共享代码，都要从远程仓库中拉取；
- **禁止**通过 U 盘、移动硬盘或其它网络途径传输源代码；
- 下次阶段性评审开始，增加源代码管理内容。

## 参考书与软件

- **参考书**：《Pro Git》（在线 http://iissnan.com/progit/）；
- **软件下载**：Git-2.10.2-64-bit、SourceTreeSetup_1.9.6.1。
