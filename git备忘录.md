## 前提条件
### 安装 Git：
确保服务器上已经安装了 Git。如果没有，使用以下命令安装：
```sh
sudo apt update
sudo apt install git
```
### 配置 SSH 密钥（推荐）：
检查服务器上是否已经有 SSH 密钥：
```sh
ls ~/.ssh
```
如果没有 `.ssh/id_rsa` 和 `.ssh/id_rsa.pub`，生成一对新的 SSH 密钥：
```sh
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
将公钥添加到 GitHub：
```sh
cat ~/.ssh/id_rsa.pub
```
将输出复制到 [GitHub SSH 设置页面](https://github.com/settings/keys)。
### GitHub 仓库准备：
创建一个新的 GitHub 仓库或使用已有的仓库。
获取仓库的地址（如 git@github.com:your_username/your_repository.git）。
步骤
1. 在服务器上初始化 Git 仓库
进入需要上传的文件夹，然后初始化 Git 仓库：
```sh
cd /path/to/your/project
git init
```
2. 添加远程仓库
将 GitHub 仓库的地址添加为远程仓库：
```sh
git remote add origin git@github.com:your_username/your_repository.git
```
3. 添加文件并提交
将文件夹中的文件添加到 Git 并提交：
```sh
git add .
git commit -m "Initial commit"
```
4. 推送到 GitHub
推送到主分支（main 或 master，根据你的仓库分支命名）：
```sh
git branch -M main  # 如果分支是 main
git push -u origin main
```

## VSCode
通过 VSCode 使用 Cirrus 连接操作
### 连接到服务器：
打开 VSCode 并安装 `Remote - SSH` 插件。
配置 SSH 主机，在 `~/.ssh/config` 中添加服务器信息：
```sh
Host your_server
    HostName server_ip_or_domain
    User your_username
    IdentityFile ~/.ssh/id_rsa
```
在 VSCode 中通过 Remote-SSH: Connect to Host 连接服务器。
在 VSCode 中操作 Git：

打开 VSCode 的集成终端（快捷键：Ctrl + ~）。
进入项目文件夹并执行上面提到的 Git 操作（初始化、添加远程仓库、提交和推送）。
遇到常见问题的解决方案
SSH 认证失败：

检查 `~/.ssh/config` 是否正确配置。
确保 ssh-agent 正在运行：
```sh
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_rsa
```
没有权限推送到 GitHub：
确保你已将服务器的公钥添加到 GitHub。
测试连接：
```sh
ssh -T git@github.com
```
分支命名冲突： 如果推送时提示分支冲突，运行以下命令：
```sh
git pull origin main --rebase
git push -u origin main
```
这样，你就可以从服务器上直接将文件夹推送到 GitHub，同时还能通过 VSCode 的远程连接轻松操作！

### 完整操作脚本
```sh
# 进入项目目录
cd /path/to/your/project

# 初始化 Git 仓库（如果尚未初始化）
git init

# 添加远程仓库地址
git remote add origin https://github.com/zhangyufan123/MPP.git

# 检查远程仓库是否添加成功
git remote -v

# 添加所有文件到暂存区
git add .

# 提交更改
git commit -m "Initial commit or your commit message"

# 设置分支为 main（或 master，根据你的仓库分支名称）
git branch -M master

# 推送到远程仓库
git push -u origin master
```
### 注意事项
确认分支名称： 如果远程仓库的默认分支不是 main，需要根据远程仓库的分支名称替换。
验证权限： 如果你的远程仓库需要身份验证，建议使用 SSH 代替 HTTPS：
```sh
git remote set-url origin git@github.com:zhangyufan123/MPP.git
```
确保 SSH 密钥已正确配置到 GitHub。

### 冲突
远程分支存在冲突，无法直接推送

以下是解决方法的步骤：
解决步骤
1. 拉取远程分支并合并到本地
执行以下命令，从远程仓库获取最新内容并与本地合并：
```sh
git pull origin master --rebase
```
`--rebase` 会将本地的提交重新应用到远程仓库的提交之上，保持提交历史的线性。
如果有冲突，Git 会提示你解决冲突。
解决冲突后：

手动编辑冲突的文件，解决冲突并保存。
标记冲突已解决：
```sh
git add .
```
继续执行 rebase：
```sh
git rebase --continue
```
2. 推送代码到远程仓库
在完成 rebase 或合并后，推送代码到远程仓库：
```sh
git push origin master
```
验证远程仓库分支
你也可以使用以下命令检查远程分支的状态：
```sh
git fetch origin
git log origin/master --oneline
```
通过对比日志确认远程分支和本地分支的差异，再选择合并或覆盖策略。

建议
如果远程仓库中已有不需要的文件，你可以清空远程分支并推送本地代码（需要强制推送）：
```sh
git push origin master --force
```

## 更新
更新之前上传的文件夹中的部分文件
要更新 GitHub 仓库中的文件，你需要按照以下步骤操作：

### 更新 GitHub 仓库的流程
1. 确保在正确的仓库目录下
首先，进入你的本地 Git 仓库目录：
```sh
cd /path/to/your/project
```
2. 检查当前 Git 状态
运行以下命令，查看哪些文件被修改或新增：
```sh
git status
```
3. 添加更新的文件
如果你修改了某些文件，并希望更新它们：
```sh
git add .
```
或者，只添加某个特定的文件：
```sh
git add filename
```
4. 提交更改
使用 git commit 提交更改，并写上提交信息：
```sh
git commit -m "Updated some files"
```
5. 拉取远程最新代码（避免冲突）
为了防止推送失败（如果远程仓库有更新），建议先拉取远程仓库的最新内容：
```sh
git pull origin master --rebase
```
如果有冲突，Git 会提示你手动解决冲突，解决后运行：
```sh
git add .
git rebase --continue
```
6. 推送到 GitHub
最后，将更改推送到远程仓库：
```sh
git push origin master
```

### 注意 [rejected] master -> master (fetch first)
如果推送失败，并提示你需要先拉取远程仓库：
```sh
git pull origin master --rebase
git push origin master
```
2. 提示 fatal: refusing to merge unrelated histories
如果远程仓库与本地仓库历史不匹配，使用：
```sh
git pull origin master --allow-unrelated-histories
git push origin master
```
3. 需要强制推送（谨慎使用）
如果你确定本地的更改应该覆盖远程仓库：
```sh
git push origin master --force
```
⚠️ 注意：强制推送会覆盖远程仓库的历史记录，谨慎使用！

总结
修改文件 ➝ `git status`
添加文件 ➝ `git add .`
提交更改 ➝ `git commit -m "更新说明"`
拉取远程代码（避免冲突） ➝ `git pull origin master --rebase`
推送到 GitHub ➝ `git push origin master`

## 克隆 GitHub 仓库
### HTTPS
方式 1：使用 HTTPS（需要输入 GitHub 账号密码或 Token）
```sh
git clone https://github.com/zhangyufan123/MPP.git
```
如果 GitHub 开启了双因素认证，你需要使用 GitHub Personal Access Token 代替密码。
### SSH
方式 2：使用 SSH（推荐）
如果你已经在 Cirrus 服务器上配置了 SSH Key 并添加到 GitHub：
```sh
git clone git@github.com:zhangyufan123/MPP.git
```
### 同步
同步最新代码
如果仓库已经存在，而你想获取最新更新：
```sh
git pull origin master
```
```sh
git pull origin master --rebase
```