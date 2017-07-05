![git](/gybin02/wiki/blob/master/git_big_jb51.jpg)
* 查看远程 Repo 地址
```
$ git remote -v
```
* 查看 Repo 当前状态：
```
git status
```
* 查看 所有分支
```
git branch -a
```
* 新增文件
```
git add -A //or  git add . （add 全部）
```
* 提交 内容
```
git  commit -m "Hello"
```
* 提交 全部，包括 新增
```
git commit -am "Hello"
```
* 还原提交：
```
git reset HEAD,   git reset HEAD^ (还原到前一个提交)
```

*  拉取数据
```
git pull
>$ git pull <远程库名> <远程分支名>:<本地分支名>  

```
* 推送数据
```
git push
:ab:  git push <远程主机名> <本地分支名>:<远程分支名>
```
*  切换分支：
``` 
git checkout  feature_1.0
```
* 新建分支并 切换分支
```
git checkout -b feature_1.0
```
* 推送的远程服务端分支：
```
git push origin feature_2.0
```
* 更改Git 远程地址，并推送到远程服务器
```
git remote set-url --add origin git@git.meiyou.im:zhengxiaobin/k9mail.git
 git remove -v
//删除旧的
git remote set-url --delete origin  git@github.com:scoute-dich/K9-MailClient.git
//Push 新的
git push origin master
// 可以直接用一句新的替代
 git remote set-url [--push] <name> <newurl> [<oldurl>]
```
* 新增远程Git 服务器，然后可以一键Push到多个远程Git库
```
git remote set-url --add origin git@git.meiyou.im:zhengxiaobin/k9mail.git
```
* git clone 
```
git clone https://github.com/...
//clone 某个分支：
git clone -b b1 https://github.com/...
```
* 新增并推送新分支：
```
execCmd("git checkout -b "+branch_name)
execCmd("git push origin "+branch_name)
execCmd("git branch --set-upstream-to=origin/"+branch_name+" "+branch_name)
```

### 自带Vi 操作
* 在「命令行模式（command mode）」下按一下字母「i」就可以进入「插入模式（Insert mode）」，这时候你就可以开始输入文字了。 
* 「ESC」键转到「命令行模式（command mode）」
* 在「命令行模式（command mode）」下，按一下「：」冒号键进入「Last line mode」,可以退出vi及保存文件 
```
: w filename （输入 「w filename」将文章以指定的文件名filename保存） 
: wq (输入「wq」，存盘并退出vi) 
: q! (输入q!， 不存盘强制退出vi) 
```

### GitHub
* 生成 Github badge

https://shields.io/



