# GitLab 使用说明文档

> 本文档面向团队全体成员，涵盖 GitLab 的基础操作、团队协作、项目管理等完整内容。

**文档版本**: v2.1.0 | **更新日期**: 2026-03-13

---

## 📋 目录

- [1. GitLab 简介](#1-gitlab-简介)
- [2. 管理员指南](#2-管理员指南)
  - [2.1 用户管理](#21-用户管理)
  - [2.2 项目管理](#22-项目管理)
- [3. 开发人员指南](#3-开发人员指南)
  - [3.1 账户登录与设置](#31-账户登录与设置)
  - [3.2 创建项目](#32-创建项目)
  - [3.3 Git 基础操作](#33-git-基础操作)
  - [3.4 VS Code 中使用 Git](#34-vs-code-中使用-git)
- [4. 附录](#4-附录)

---

## 1. GitLab 简介

### 1.1 访问地址

| 项目 | 地址 |
|------|------|
| **Web 登录地址** | http://192.168.200.12:8088/ |

### 1.2 核心概念

| 概念 | 说明 |
|------|------|
| **项目 (Project)** | 存放代码的仓库 |
| **组 (Group)** | 项目的集合，便于统一管理 |
| **问题 (Issue)** | 用于追踪 bug、功能需求和任务 |
| **合并请求 (MR)** | 代码合并请求，用于代码审查 |
| **流水线 (Pipeline)** | CI/CD 自动化构建、测试、部署流程 |

---

## 2. 管理员指南

> 本节仅适用于 GitLab 管理员

### 2.1 用户管理

#### 创建用户

1. 登录 **root** 账户
2. 点击顶部菜单 `Admin`
3. 左侧菜单选择 `New User`
4. 填写用户信息：

| 字段 | 说明 |
|------|------|
| **Name** | 显示名称 |
| **Username** | 登录用户名 |
| **Email** | 邮箱地址 |

5. 点击 `Create user`

#### 重置用户密码

1. `Admin` → `Users` → 选择用户
2. 点击 `Edit`
3. 设置新密码或发送密码重置邮件

#### 用户权限级别

| 角色 | 权限说明 |
|------|----------|
| **Owner** | 项目所有者，完全控制权限 |
| **Maintainer** | 维护者，可推送代码、管理分支、合并 MR |
| **Developer** | 开发者，可推送代码、创建分支 |
| **Reporter** | 报告者，只读权限，可创建 Issue |
| **Guest** | 访客，仅查看公开内容 |

### 2.2 项目管理

#### 创建项目

1. 点击 `Create a project` 按钮
2. 选择创建方式：

| 方式 | 说明 |
|------|------|
| **Create blank project** | 创建空项目 |
| **Create from template** | 从模板创建 |
| **Import project** | 导入现有项目 |

3. 填写项目信息：

| 字段 | 说明 |
|------|------|
| **Project name** | 项目名称 |
| **Project URL** | 项目路径 |
| **Visibility Level** | 可见性 |

4. 点击 `Create project`

#### 项目可见性

| 可见级别 | 说明 |
|----------|------|
| **Private** | 私有，只有项目成员可见 |
| **Internal** | 内部，所有登录用户可见 |
| **Public** | 公开，所有人可见 |

#### 项目成员管理

1. 进入项目 → `Manage` → `Members`
2. 点击 `Invite members`
3. 输入用户名或邮箱
4. 选择角色权限
5. 设置过期期限（可选）

---

## 3. 开发人员指南

### 3.1 账户登录与设置

#### 首次登录

1. 访问 GitLab 地址：http://192.168.200.12:8088/
2. 输入管理员分配的用户名和密码
3. 首次登录建议修改密码

#### 个人设置

点击左上角头像 → `Edit profile`

| 设置项 | 说明 |
|--------|------|
| **Profile** | 个人资料、头像、简介 |
| **Account** | 用户名、邮箱、密码修改 |
| **Preferences** | 界面主题、语言、通知设置 |
| **SSH Keys** | 添加 SSH 公钥 |
| **GPG Keys** | 添加 GPG 密钥用于签名 |

#### 添加 SSH 密钥

##### Ubuntu/Linux 系统

```bash
# 1. 检查是否已有 SSH 密钥
ls -la ~/.ssh

# 2. 生成 SSH 密钥（如果没有）
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
# 按提示操作：
# - 保存路径：直接回车（默认 ~/.ssh/id_rsa）
# - 设置密码：可输入密码或直接回车（无密码）

# 3. 查看公钥
cat ~/.ssh/id_rsa.pub

# 4. 复制公钥内容（从 ssh-rsa 开始到邮箱结束）

# 5. 添加到 GitLab
# 登录 GitLab -> 右上角头像 -> Settings -> SSH Keys
# -> 粘贴公钥内容 -> Add key

# 6. 测试连接
ssh -T git@192.168.200.12
```

##### Windows 系统

**使用 PowerShell 或 CMD：**

```powershell
# 1. 打开 PowerShell，检查是否已有 SSH 密钥
dir C:\Users\你的用户名\.ssh

# 2. 生成 SSH 密钥（如果没有）
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
# 按提示操作：
# - 保存路径：直接回车（默认 C:\Users\你的用户名\.ssh\id_rsa）
# - 设置密码：可输入密码或直接回车（无密码）

# 3. 查看公钥
type C:\Users\你的用户名\.ssh\id_rsa.pub

# 4. 复制公钥内容

# 5. 添加到 GitLab（同 Linux）
```

**使用 Git Bash：**

```bash
# 1. 打开 Git Bash

# 2. 生成 SSH 密钥
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# 3. 查看并复制公钥
cat ~/.ssh/id_rsa.pub

# 4. 或者在记事本中打开公钥文件
notepad ~/.ssh/id_rsa.pub
```

##### 复制公钥方法

| 系统 | 复制方法 |
|------|----------|
| **Linux/Mac** | `cat ~/.ssh/id_rsa.pub` 然后选中复制 |
| **Windows PowerShell** | `type C:\Users\用户名\.ssh\id_rsa.pub` 然后选中复制 |
| **Windows** | 直接用记事本打开 `C:\Users\用户名\.ssh\id_rsa.pub` 复制内容 |
| **Git Bash** | `cat ~/.ssh/id_rsa.pub | clip` 直接复制到剪贴板 |

### 3.2 创建项目

#### 创建新项目

1. 点击 `Create a project`
2. 选择 `Create blank project`
3. 填写项目信息：

| 字段 | 值示例 |
|------|--------|
| **Project name** | my-project |
| **Visibility Level** | Private |

4. 取消勾选 `Initialize repository with a README`（如有本地代码）
5. 点击 `Create project`

> **注意**：这里需要先安装 Git，参考文档：[有道云笔记 - Git 安装和使用](https://share.note.youdao.com/s/VFHnCwbM)

#### 克隆项目

```bash
# HTTPS 方式（需要输入密码）
git clone http://192.168.200.12:8088/username/my-project.git

# SSH 方式（需要配置 SSH 密钥）
git clone git@192.168.200.12:username/my-project.git
```

### 3.3 Git 基础操作

#### 配置 Git

```bash
# 设置用户名和邮箱
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

#### 推送本地项目到 GitLab

##### 方法一：本地项目还不是 Git 仓库

```bash
# 1. 在 GitLab 上创建空项目（不要初始化 README）
# 假设项目地址：git@192.168.200.12:qin/myproject.git

# 2. 进入本地项目目录
cd /path/to/your/project

# 3. 初始化 Git
git init

# 4. 添加所有文件
git add .

# 5. 创建首次提交
git commit -m "Initial commit"

# 6. 添加远程仓库
git remote add origin git@192.168.200.12:qin/myproject.git

# 7. 推送到远程
# 如果远程默认分支是 main：
git push -u origin main

# 如果远程默认分支是 master：
git push -u origin master

# 或者先查看远程分支名，然后推送当前分支
git push -u origin HEAD
```

##### 方法二：本地项目已经是 Git 仓库

```bash
# 1. 在 GitLab 上创建空项目
# 2. 进入本地项目目录
cd /path/to/your/project

# 3. 查看当前状态和分支
git status
git branch

# 4. 添加远程仓库（如果还没有）
git remote add origin git@192.168.200.12:qin/myproject.git

# 如果已有 origin，想更换：
git remote set-url origin git@192.168.200.12:qin/myproject.git

# 5. 推送现有代码
# 根据当前分支名推送
git push -u origin master
# 或
git push -u origin main

# 或推送所有分支
git push -u origin --all
```

#### 常用 Git 命令

| 操作 | 命令 |
|------|------|
| 查看分支 | `git branch` |
| 创建新分支 | `git branch feature-xxx` |
| 切换分支 | `git checkout feature-xxx` 或 `git switch feature-xxx` |
| 创建并切换分支 | `git checkout -b feature-xxx` 或 `git switch -c feature-xxx` |
| 查看远程仓库 | `git remote -v` |
| 拉取最新代码 | `git pull origin main` |
| 查看提交历史 | `git log` |
| 查看文件差异 | `git diff` |
| 撤销未提交的修改 | `git checkout -- file.txt` |
| 查看当前状态 | `git status` |

### 3.4 VS Code 中使用 Git

#### 克隆项目

1. 打开 VS Code
2. 点击左侧源代码管理图标，或按 `Ctrl+Shift+G`
3. 点击"克隆仓库"
4. 粘贴 GitLab 仓库地址（SSH 或 HTTPS）
5. 选择存放位置
6. 输入 GitLab 用户名和密码（如使用 HTTPS）

#### 提交代码

1. 修改文件内容
2. **每次提交前先拉取最新内容**
3. 点击源代码管理面板查看修改
4. 填写提交信息，点击"提交"
5. 点击"同步更改"推送到远程

#### 常用操作

| 操作 | 快捷键/方式 |
|------|-------------|
| 查看更改 | `Ctrl+Shift+G` |
| 提交 | 源代码管理面板 → 填写信息 → `Ctrl+Enter` |
| 推送 | `...` → `推送` 或 `同步更改` |
| 拉取 | `...` → `拉取` |
| 切换分支 | 左下角分支名 → 选择分支 |
| 创建分支 | 左下角分支名 → `新建分支` |

---

## 4. 附录

### A. 参考文档

| 文档 | 链接 |
|------|------|
| Git 安装和使用 | [有道云笔记](https://share.note.youdao.com/s/VFHnCwbM) |

### B. 联系方式

如有问题，请联系：

- **GitLab 地址**: http://192.168.200.12:8088/
- **技术支持**: tech-support@example.com
- **GitLab 管理员**: admin@example.com

---

**文档版本**: v2.1.0
**更新日期**: 2026-03-13
**维护团队**: 技术部
