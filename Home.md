# GitHub 项目维护流程
## 初始化连接仓库（必看）
```
git clone https://github.com/guts-yang/OpsWarden.git

# 克隆后自动配置好 origin，直接可以 pull/push
cd OpsWarden
```
## 日常开发流程（必看）
```
# 1. 开始工作前，先拉取最新代码
git pull origin main

# 2. 做修改（编写代码、添加文件等）

# 3. 查看改动了什么
git status
git diff

# 4. 暂存要提交的文件
git add <文件路径>         # 指定文件
git add frontend/          # 指定目录
git add .                  # 全部 常用

# 5. 提交（写清楚做了什么）
git commit -m "feat: 添加工单系统前端页面"

# 6. 创建个人分支
git checkout -b xxx  # 举例，应当改成自己的名字拼音首字母简写

# 7. 推送到 GitHub
git push origin main
```
---
## 多人协作 / 功能分支（推荐）
```
# 新建功能分支开发
git checkout -b feat/backend-api

# 开发完成后合并回 main
git checkout main
git merge feat/backend-api

# 或在 GitHub 上发起 Pull Request（更规范）
git push origin feat/backend-api
# → 然后在 GitHub 网页上创建 PR
```
---
## 其他常用命令
```
git log --oneline          # 查看提交历史
git diff HEAD~1            # 和上一次提交对比
git stash                  # 临时保存未完成的改动
git stash pop              # 恢复保存的改动
```