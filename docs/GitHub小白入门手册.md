# GitHub 小白入门完全指南

从零开始掌握 GitHub 基础操作

---

## 目录

1. [创建 GitHub 账号](#1-创建-github-账号)
2. [安装 Git 工具](#2-安装-git-工具)
3. [配置 SSH 密钥](#3-配置-ssh-密钥)
4. [创建和克隆仓库](#4-创建和克隆仓库)
5. [上传文件（首次提交）](#5-上传文件首次提交)
6. [更新文件（修改和提交）](#6-更新文件修改和提交)
7. [常用 Git 命令速查](#7-常用-git-命令速查)
8. [常见问题解决](#8-常见问题解决)

---

## 1. 创建 GitHub 账号

GitHub 是全球最大的代码托管平台，首先需要注册一个账号。

### 1.1 注册步骤

**第一步：访问官网**
```
https://github.com
```
点击右上角的「Sign up」按钮。

**第二步：填写注册信息**
- 邮箱：使用你的常用邮箱（建议使用 Gmail 或企业邮箱）
- 密码：至少 8 位，包含字母、数字、特殊字符
- 用户名：全局唯一，建议使用英文 + 数字组合

**第三步：验证邮箱**
注册后会收到一封验证邮件，点击链接完成验证。

> 💡 建议：在个人资料中添加头像和简介，这样在其他人的贡献者列表中更容易识别你。

---

## 2. 安装 Git 工具

Git 是版本控制工具，是使用 GitHub 的必备软件。

### 2.1 Windows 系统安装

下载地址：
```
https://git-scm.com/download/win
```

安装时一路「Next」即可，建议勾选：「Git Bash Here」选项。

### 2.2 macOS 系统安装

```bash
brew install git
```

或者下载安装包：
```
https://git-scm.com/download/mac
```

### 2.3 Linux 系统安装

```bash
# Ubuntu/Debian
sudo apt install git

# CentOS/RHEL
sudo yum install git
```

### 2.4 验证安装

```bash
git --version
```

如果显示版本号，说明安装成功！

### 2.5 配置用户信息

首次使用需要配置你的用户名和邮箱：

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

> ⚠️ 邮箱必须与 GitHub 账号注册邮箱一致，否则提交无法正确归属到你的账号！

---

## 3. 配置 SSH 密钥

SSH 密钥可以实现免密登录 GitHub，避免每次 push 都输入密码。

### 3.1 检查是否已有 SSH 密钥

```bash
ls ~/.ssh
```

如果有 `id_rsa` 或 `id_ed25519` 文件，说明已有密钥，可以跳过生成步骤。

### 3.2 生成 SSH 密钥

```bash
ssh-keygen -t ed25519 -C "你的GitHub邮箱"
```

执行后按三次回车即可（不设置密码）。

### 3.3 复制公钥到 GitHub

**第一步：查看公钥内容**

```bash
cat ~/.ssh/id_ed25519.pub
```

或者（更方便的方式）：

```bash
# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub | clip

# macOS
cat ~/.ssh/id_ed25519.pub | pbcopy

# Linux
xclip -sel clip < ~/.ssh/id_ed25519.pub
```

**第二步：添加到 GitHub**

1. 打开 GitHub，点击右上角头像 → **Settings**
2. 左侧菜单选择「SSH and GPG keys」
3. 点击「New SSH key」
4. Title 填写任意名称（如：My Laptop）
5. Key 粘贴刚才复制的公钥内容
6. 点击「'Add SSH key」」

### 3.4 测试连接

```bash
ssh -T git@github.com
```

如果看到：
```
Hi 用户名! You've successfully authenticated...
```
说明配置成功！

> ⚠️ 如果首次连接出现「Are you sure...」提示，输入 yes 即可。

---

## 4. 创建和克隆仓库

仓库（Repository）是存放代码和文件的地方。

### 4.1 在 GitHub 创建仓库

1. 点击页面右上角的 **+** → **New repository**
2. 填写仓库名称（如：my-first-project）
3. 选择 **Public**（公开）或 **Private**（私有）
4. 建议不勾选「Initialize this repository」
5. 点击「Create repository」

> 💡 公开仓库任何人都能查看，私有仓库只有你能访问（免费版）。

### 4.2 克隆仓库到本地

在仓库页面，点击「Code」'按钮，选择 **SSH**，复制地址：

```bash
git@github.com:用户名/仓库名.git
```

然后在本地克隆：

```bash
git clone git@github.com:用户名/仓库名.git
```

进入仓库目录：

```bash
cd 仓库名
```

---

## 5. 上传文件（首次提交）

现在你可以向仓库中添加文件了！

### 5.1 添加文件到仓库

**第一种方式：直接复制文件到仓库文件夹**

**第二种方式：创建新文件**

```bash
# 创建一个 README.md 文件
echo '# 我的第一个项目' > README.md
echo '这是项目说明文件' >> README.md
```

### 5.2 Git' 三步曲：添加、提交、推送

**第一步：查看状态**

```bash
git status
```

会显示哪些文件是新增或修改的。

**第二步：添加到暂存区**

```bash
# 添加单个文件
git add README.md

# 添加所有文件
git add .

# 添加所有修改的文件（不包括新建的）
git add -u
```

**第三步：提交到本地仓库**

```bash
git commit -m "初始提交：添加 README 文件"
```

> 💡 提交信息必须用英文双引号，简明扼要地说明本次改动。

**第四步：推送到 GitHub**

```bash
git push
```

首次推送可能需要设置上游分支：

```bash
git push -u origin main
```

> ⚠️ 如果提示 'Updates were rejected'，说明 GitHub 上有本地没有的内容，需要先 pull！

---

## 6. 更新文件（修改和提交）

日常开发中，你将不断地修改、提交、推送文件。

### 6.1 修改文件

用任意编辑器修改仓库中的文件，比如 README.md。

### 6.2 提交修改

```bash
# 1. 查看修改内容
git diff

# 2. 添加修改的文件
git add README.md

# 3. 提交
git commit -m "更新：添加项目介绍"

# 4. 推送
git push
```

### 6.3 拉取远程更新

如果你在其他地方或 GitHub 网页上修改了文件，需要先拉取：

```bash
git pull
```

或者更安全的合并方式：

```bash
git pull --rebase
```

---

## 7. 常用 Git 命令速查

### 7.1 基础命令

```bash
git init              # 初始化本地仓库
git clone <url>        # 克隆远程仓库
git status             # 查看当前状态
git log                # 查看提交历史
```

### 7.2 分支操作

```bash
git branch            # 查看分支
git branch <name>     # 创建分支
git checkout <name>    # 切换分支
git checkout -b <name> # 创建并切换分支
git merge <name>      # 合并分支到当前
```

### 7.3 暂存与提交

```bash
git add <file>        # 添加文件到暂存区
git add .              # 添加所有文件
git commit -m "msg"   # 提交
git commit --amend     # 修改最后一次提交
```

### 7.4 远程操作

```bash
git push               # 推送
git pull               # 拉取
git fetch              # 获取远程更新（不合并）
git remote -v          # 查看远程仓库地址
```

### 7.5 撤销操作

```bash
git reset <file>      # 取消暂存
git checkout -- <file> # 撤销工作区修改
git reset --hard HEAD  # 撤销所有未提交的修改
```

> ⚠️ 撤销命令有风险，使用前确保了解后果！

---

## 8. 常见问题解决

### 8.1 每次推送都要输入密码

**原因：**使用了 HTTPS 而不是 SSH 方式克隆

**解决：**重新用 SSH 克隆

```bash
git remote set-url origin git@github.com:用户名/仓库名.git
```

### 8.2 推送被拒绝：Updates were rejected

**原因：**远程仓库有本地没有的更改

**解决：**先拉取再推送

```bash
git pull --rebase
git push
```

### 8.3 无法合并：conflict

**原因：**同一行代码被修改了不同内容

**解决：**手动编辑冲突文件，解决后继续提交

```bash
# 1. 打开冲突文件，找到 <<<<< HEAD 标记
# 2. 保留需要的代码，删除冲突标记
# 3. git add <文件>
# 4. git rebase --continue
# 5. git push
```

### 8.4 SSH 连接失败：Permission denied

**可能原因和解决：**
- SSH 密钥未添加到 GitHub' → 重新添加公钥
- 使用了错误的密钥 → 检查 ~/.ssh 配置
- 防火墙阻止 → 检查网络设置

### 8.5 忘记提交信息，怎么修改

```bash
# 修改最后一次提交的注释
git commit --amend -m "新的提交信息"

# 注意：如果已推送，需要强制推送（谨慎使用）
git push --force
```

---

## 🎉 恭喜你！

你已经掌握了 GitHub 的基础操作！

**下一步建议：**
- 学习分支管理
- 尝试 Pull Request
- 探索 GitHub Actions 自动化

GitHub 官方文档：https://docs.github.com
