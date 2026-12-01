---
title: Git使用技巧
date: 2026-12-01T22:28:04+08:00
draft: false
categories:
  - 技术分享
tags:
  - Git
---

下面是**开发日常版 Git 技巧**，只保留高频命令，按工作流分组。

## 1. 初始化与远程

```bash
# 克隆仓库
git clone <仓库地址>

# 本地初始化
git init

# 关联远程仓库
git remote add origin <仓库地址>

# 查看远程地址
git remote -v

# 拉取并建立分支跟踪
git pull origin main
```

## 2. 查看状态

```bash
# 查看文件改动状态
git status

# 查看具体改动
git diff

# 查看暂存区改动
git diff --cached

# 查看提交历史
git log --oneline --graph --all

# 查看最近 10 条提交
git log --oneline -10
```

推荐设置别名：

```bash
git config --global alias.lg "log --oneline --graph --all"
```

之后直接：

```bash
git lg
```

## 3. 提交代码

```bash
# 查看改动
git status

# 添加指定文件
git add src/App.java

# 添加全部改动
git add .

# 提交
git commit -m "feat: 用户登录接口增加参数校验"

# 修改最近一次提交信息
git commit --amend -m "fix: 修复登录参数校验问题"
```

提交信息建议格式：

```bash
feat: 新功能
fix: 修复 Bug
refactor: 重构代码
docs: 文档修改
style: 格式调整
test: 测试相关
chore: 构建、依赖、配置
```

## 4. 分支操作

```bash
# 查看本地分支
git branch

# 查看所有远程分支
git branch -a

# 创建并切换分支
git switch -c feature/login

# 切换分支
git switch main

# 删除本地分支
git branch -d feature/login

# 强制删除未合并分支
git branch -D feature/login

# 推送新分支到远程
git push -u origin feature/login
```

## 5. 合并与变基

### 普通合并

```bash
git switch main
git pull
git merge feature/login
```

### 推荐：功能分支变基

```bash
git switch feature/login
git fetch origin
git rebase origin/main
```

解决冲突后：

```bash
git add .
git rebase --continue
```

取消变基：

```bash
git rebase --abort
```

## 6. 推送与拉取

```bash
# 推送当前分支
git push

# 首次推送并关联远程分支
git push -u origin feature/login

# 拉取远程更新
git pull

# 只获取远程信息，不合并
git fetch origin
```

## 7. 撤销改动

### 撤销工作区未暂存修改

```bash
git restore src/App.java
```

### 撤销全部未暂存修改

```bash
git restore .
```

### 取消暂存

```bash
git restore --staged src/App.java
```

### 回退到上一个提交，保留代码改动

```bash
git reset --soft HEAD~1
```

### 回退到上一个提交，丢弃暂存区

```bash
git reset --mixed HEAD~1
```

### 危险：丢弃所有未提交改动

```bash
git reset --hard HEAD
```

## 8. 临时保存现场

正在开发，需要临时切分支：

```bash
# 保存当前改动
git stash

# 查看暂存列表
git stash list

# 恢复最近一次
git stash pop

# 恢复指定 stash
git stash apply stash@{0}

# 删除指定 stash
git stash drop stash@{0}
```

## 9. 撤销远程错误提交

### 方式一：新增反向提交，安全

```bash
git revert <commit-id>
git push
```

### 方式二：强制覆盖历史，仅个人分支使用

```bash
git reset --hard <commit-id>
git push --force-with-lease
```

不要对多人协作的 `main` 分支强制推送。

## 10. 查看某段代码是谁改的

```bash
git blame src/App.java
```

查看某个文件历史：

```bash
git log --oneline -- src/App.java
```

## 11. 常用配置

```bash
# 用户名
git config --global user.name "你的名字"

# 邮箱
git config --global user.email "你的邮箱"

# 默认分支名
git config --global init.defaultBranch main

# 彩色输出
git config --global color.ui true

# 查看全局配置
git config --global --list
```

## 12. 日常标准流程

```bash
# 1. 拉取最新代码
git switch main
git pull

# 2. 新建功能分支
git switch -c feature/order-list

# 3. 开发后提交
git add .
git commit -m "feat: 订单列表增加分页"

# 4. 同步主分支最新代码
git fetch origin
git rebase origin/main

# 5. 推送
git push -u origin feature/order-list

# 6. 提交 Merge Request / Pull Request
gh pr create --base main --title "feat: 订单列表增加分页"
```

## 最实用的 10 条命令

```bash
git status
git diff
git add .
git commit -m "feat: 描述"
git switch -c feature/xxx
git pull
git push
git stash
git log --oneline -10
git restore .
```

记住一个原则：**`git reset --hard` 和 `git push --force` 会丢代码，提交前先确认。**
