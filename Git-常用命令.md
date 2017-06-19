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
git add -A // git add .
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


### 自带Vi 操作
* 在「命令行模式（command mode）」下按一下字母「i」就可以进入「插入模式（Insert mode）」，这时候你就可以开始输入文字了。 
* 「ESC」键转到「命令行模式（command mode）」
* 在「命令行模式（command mode）」下，按一下「：」冒号键进入「Last line mode」,可以退出vi及保存文件 
```
: w filename （输入 「w filename」将文章以指定的文件名filename保存） 
: wq (输入「wq」，存盘并退出vi) 
: q! (输入q!， 不存盘强制退出vi) 
```

### Mac 常用命令行：
* 进入目录：
```
cd Download
```
* 列出目录下的所有文件
```
ls
```
* 创建目录：
```
mkdir  newFolder
```
* 打开文件
```
open test.txt
```
* 删除
```
#rm -r xxx //删除名字为xxx的文件夹及其里面的所有文件 
#rm xxx //删除文件xxx 
#rmdir xxx //删除xxx的文件夹
```

###  ADB 命令
* 查看手机连接情况：
```
adb devices
```
*  安装 APK
```
adb install  [-r] xxx.apk
-r replace 替换掉
```
* 卸载APK；
```
adb uninstall [-k] <package>
-k keep ,是否保留缓存文件 
```
* 从电脑上发送文件到设备
```
adb push <本地路径> <远程路径>
```　
* 从设备上下载文件到电脑
```
adb pull <远程路径> <本地路径>
```
* 后台杀掉应用
```
adb shell 
然后 
am force-stop <package>
或者
am kill <package>
```
>  am命令，am全称activity manager，你能使用am去模拟各种系统的行为，例如去启动一个activity，强制停止进程，发送广播进程，修改设>   备屏幕属性等等
>  命令窗口通过adb shell 进入android 的Linux命令界面，输入am -help.
* 清除应用缓存
```
adb shell pm clear <PACKAGE>
```

### GitHub
* 生成 Github badge

https://shields.io/



