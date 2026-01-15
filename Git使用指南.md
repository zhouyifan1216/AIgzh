# GitHub 仓库绑定与使用完整指南

> **适用人群：** Git小白用户
> **创建时间：** 2025-01-15
> **项目仓库：** https://github.com/zhouyifan1216/AIgzh

---

## 📋 目录

1. [前期准备](#前期准备)
2. [完整配置流程](#完整配置流程)
3. [日常使用命令](#日常使用命令)
4. [常见问题与解决方案](#常见问题与解决方案)
5. [注意事项总结](#注意事项总结)

---

## 🎯 前期准备

### 1. 必需账号和工具

- ✅ **GitHub账号**：已注册（用户名：zhouyifan1216）
- ✅ **Git工具**：已安装
- ✅ **ABC加速器**：已安装并开启
- ✅ **代码编辑器**：VS Code（推荐）

### 2. 重要信息记录

```
GitHub用户名：zhouyifan1216
GitHub邮箱：2495274143@qq.com
仓库地址：https://github.com/zhouyifan1216/AIgzh.git
本地项目路径：c:\Users\wuyif\Desktop\gzh
```

---

## 🚀 完整配置流程

### 步骤1：在GitHub创建仓库

1. 登录 https://github.com
2. 点击右上角 **+** → **New repository**
3. 填写仓库信息：
   - **Repository name**: `AIgzh`（或您想要的名字）
   - **Description**: `AI博主公众号文章监控`
   - **Public** 或 **Private**（根据需要选择）
4. 点击 **Create repository**
5. **不要勾选** "Add a README file"（避免后续合并冲突）

### 步骤2：初始化本地Git仓库

```bash
# 进入您的项目文件夹
cd c:\Users\wuyif\Desktop\gzh

# 初始化Git仓库
git init
```

### 步骤3：配置Git用户信息

```bash
# 设置用户名
git config user.name "zhouyifan1216"

# 设置邮箱
git config user.email "2495274143@qq.com"

# 全局配置（推荐，一次配置所有项目可用）
git config --global user.name "zhouyifan1216"
git config --global user.email "2495274143@qq.com"
```

### 步骤4：生成GitHub Personal Access Token

> ⚠️ **重要**：GitHub已不再支持密码直接推送，必须使用Token

#### 生成Token步骤：

1. 登录GitHub，点击右上角头像 → **Settings**
2. 左侧菜单最下方 → **Developer settings**
3. 点击 **Personal access tokens** → **Tokens (classic)**
4. 点击 **Generate new token (classic)**
5. 填写配置：
   - **Note**: `AIgzh项目Token`（或任意名称）
   - **Expiration**: `90 days`或`No expiration`（根据需要）
   - **权限**：勾选 ✅ **repo**（会自动勾选所有子项）
6. 点击底部的 **Generate token**
7. ⚠️ **立即复制并保存Token**（格式：`ghp_xxxxx...`）
   - **Token只会显示一次，请妥善保存！**

### 步骤5：绑定远程仓库

```bash
# 添加远程仓库地址
git remote add origin https://github.com/zhouyifan1216/AIgzh.git

# 验证远程仓库配置
git remote -v
```

### 步骤6：配置Git使用ABC加速器代理

> ⚠️ **关键步骤**：如果不配置，推送会失败

```bash
# 设置HTTP代理（ABC加速器端口：51081）
git config --global http.proxy http://127.0.0.1:51081

# 设置HTTPS代理
git config --global https.proxy http://127.0.0.1:51081

# 验证代理配置
git config --global --get http.proxy
git config --global --get https.proxy
```

### 步骤7：配置凭据存储

```bash
# 使用Windows凭据管理器（推荐）
git config --global credential.helper wincred
```

### 步骤8：首次推送

```bash
# 添加所有文件到暂存区
git add .

# 创建首次提交
git commit -m "首次提交：初始化项目"

# 推送到GitHub（首次需要输入Token）
git push -u origin main
```

**首次推送时的认证：**
- 用户名：输入 `zhouyifan1216`
- 密码：⚠️ **输入您的Token（ghp_xxxxx...）**，不是GitHub密码！

---

## 📝 日常使用命令

### 基本工作流程

```bash
# 1. 进入项目目录
cd c:\Users\wuyif\Desktop\gzh

# 2. 查看当前状态
git status

# 3. 添加修改的文件
git add .                    # 添加所有文件
git add 文件名               # 添加指定文件

# 4. 提交更改
git commit -m "提交说明"

# 5. 推送到GitHub
git push
```

### 查看历史记录

```bash
# 查看提交历史
git log

# 查看简洁历史
git log --oneline

# 查看远程仓库信息
git remote -v
```

### 拉取最新代码

```bash
# 从GitHub拉取最新代码
git pull origin main
```

---

## ⚠️ 常见问题与解决方案

### 问题1：推送失败 - Authentication failed

**错误信息：**
```
fatal: Authentication failed for 'https://github.com/xxx.git'
```

**解决方案：**
1. 确认Token是否正确（不是GitHub密码）
2. 清除凭据缓存：
   ```bash
   git config --global credential.helper wincred
   ```
3. 重新推送，再次输入Token

### 问题2：推送失败 - Could not connect to server

**错误信息：**
```
fatal: unable to access 'https://github.com/xxx.git/':
Failed to connect to github.com port 443
```

**解决方案：**
1. ✅ **确认ABC加速器已开启**
2. 检查代理配置：
   ```bash
   git config --global --get http.proxy
   git config --global --get https.proxy
   ```
3. 如果没有配置，重新设置：
   ```bash
   git config --global http.proxy http://127.0.0.1:51081
   git config --global https.proxy http://127.0.0.1:51081
   ```
4. 如果ABC加速器端口不是51081，检查加速器设置获取正确端口

### 问题3：推送失败 - 拒绝更新

**错误信息：**
```
! [rejected]        main -> main (fetch first)
hint: Updates were rejected because the remote contains work...
```

**解决方案：**
```bash
# 先拉取远程代码
git pull origin main --allow-unrelated-histories

# 如果有冲突，解决冲突后：
git add .
git commit -m "合并远程代码"

# 再次推送
git push
```

### 问题4：合并冲突

**错误信息：**
```
Auto-merging README.md
CONFLICT (add/add): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

**解决方案：**
1. 打开冲突文件（会有`<<<<<<<`和`>>>>>>>`标记）
2. 手动编辑文件，保留需要的内容
3. 删除冲突标记
4. 保存文件后：
   ```bash
   git add .
   git commit -m "解决合并冲突"
   git push
   ```

### 问题5：代理端口变化

**症状：** 之前能推送，突然失败了

**原因：** ABC加速器重启后端口可能变化

**解决方案：**
1. 查看ABC加速器当前使用的端口
2. 更新Git代理配置：
   ```bash
   git config --global http.proxy http://127.0.0.1:新端口
   git config --global https.proxy http://127.0.0.1:新端口
   ```

---

## 📌 注意事项总结

### 🔐 安全相关

1. **永远不要分享Token**
   - Token就像您的密码一样重要
   - 如果Token泄露，立即到GitHub删除并重新生成

2. **不要在聊天中透露密码**
   - GitHub密码
   - Token
   - 验证码等

3. **定期更换Token**
   - 建议每3-6个月更换一次
   - 过期的Token需要重新生成

### 🌐 网络相关

1. **必须开启VPN/加速器**
   - 推送前确认ABC加速器已开启
   - 如果推送失败，首先检查VPN状态

2. **代理配置很重要**
   - 每次重新安装Git后需要重新配置代理
   - ABC加速器端口变化需要更新配置

3. **测试连接**
   - 推送前可以用 `git ls-remote origin` 测试连接

### 📁 文件管理

1. **不要提交敏感文件**
   - 密码文件
   - API密钥
   - 个人隐私数据
   - 使用 `.gitignore` 文件排除

2. **提交前检查状态**
   ```bash
   git status
   ```
   确认要提交的文件

3. **写清楚的提交说明**
   - ❌ 不好：`git commit -m "update"`
   - ✅ 好：`git commit -m "添加用户登录功能"`

### 🔄 工作流程建议

1. **先拉取后推送**
   ```bash
   git pull origin main    # 先拉取
   # 做您的修改...
   git add .
   git commit -m "说明"
   git push                # 再推送
   ```

2. **频繁提交**
   - 不要积攒太多修改
   - 完成一个小功能就提交一次

3. **使用分支（进阶）**
   - 开发新功能时创建分支
   - 测试通过后再合并到主分支

### 🆘 获取帮助

1. **Git帮助命令**
   ```bash
   git help              # 查看帮助
   git help commit       # 查看特定命令帮助
   ```

2. **GitHub官方文档**
   - https://docs.github.com

3. **常用Git教程**
   - https://git-scm.com/doc
   - https://www.liaoxuefeng.com/wiki/896043488029600

---

## ✅ 快速检查清单

推送代码前检查：

- [ ] ABC加速器已开启
- [ ] Git代理已配置（`git config --global --get http.proxy`）
- [ ] 查看当前状态（`git status`）
- [ ] 已添加修改的文件（`git add .`）
- [ ] 已创建提交（`git commit -m "说明"`）
- [ ] 确认推送的分支正确

---

## 📞 常用命令速查表

```bash
# 初始化
git init                                            # 初始化仓库
git remote add origin <仓库地址>                     # 添加远程仓库

# 配置
git config --global user.name "用户名"              # 设置用户名
git config --global user.email "邮箱"               # 设置邮箱
git config --global http.proxy http://127.0.0.1:端口 # 设置代理

# 日常操作
git status                                          # 查看状态
git add .                                           # 添加所有文件
git commit -m "说明"                                # 提交
git push                                            # 推送
git pull origin main                                # 拉取

# 查看信息
git log                                             # 查看历史
git remote -v                                       # 查看远程仓库
git config --list                                   # 查看所有配置
```

---

## 🎓 进阶学习建议

1. **了解Git基本概念**
   - 工作区、暂存区、本地仓库、远程仓库
   - 分支（branch）和合并（merge）

2. **学习常用Git命令**
   - `git branch` - 分支管理
   - `git merge` - 合并分支
   - `git stash` - 暂存修改
   - `git reset` - 回退版本

3. **使用.gitignore**
   - 创建 `.gitignore` 文件
   - 排除不需要提交的文件

---

**祝您使用Git愉快！🎉**

如有问题，可以随时查看本文档或搜索相关错误信息。
