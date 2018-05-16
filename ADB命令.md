###  ADB 命令
https://developer.android.com/studio/command-line/adb.html#IntentSpec

| 命令名        | 功能描述          | 使用举例          |
| ------------- |:-------------:| :-------------:|
adb devices| 查看手机连接情况|
adb [-s XXXX]install  [-r] xxx.apk|安装 APK|-r replace 替换掉, -s 指定设备名
adb uninstall [-k] <package>|卸载APK|-k keep ,是否保留缓存文件 
adb push <本地路径> <远程路径>|从电脑上发送文件到设备|
adb pull <远程路径> <本地路径>|从设备上下载文件到电脑|
adb shell|进入Shell 里面|

### Shell
- am= activity manager 
- pm= package Manager 

| 命令名        | 功能描述          | 使用举例          |
| ------------- |:-------------:| :-------------:|
am force-stop <package> or am kill <package>|杀掉应用|am命令，am全称activity manager，你能使用am去模拟各种系统的行为，例如去启动一个activity，强制停止进程，发送广播进程，修改设>   备屏幕属性等等； 命令窗口通过adb shell 进入android 的Linux命令界面，输入am -help
adb shell pm clear [PACKAGE] |清除应用缓存|
am start -a android.intent.action.VIEW -d meetyou.linggan:///circles/group|发送Intent; 进入App;|
adb shell monkey -v --throttle 300 --ignore-crashes -p com.lingan.seeyou 1000 |monkey 随机测试|4.1.throttle参数：指定事件之间的间隔时间 
adb shell monkey --throttle :milliseconds是时间值 ，单位毫秒 
adb shell monkey --ignore-crashes |:忽略崩溃和异常事件 |


```
ps  |grep monkey” 然后   kill pid 8111| 终止 Monkey进程|
```
```
 top -m 5 查看 Top5 CPU占用
```


```java
  Intent intent=new Intent("android.intent.action.VIEW", Uri.parse("meetyou.linggan:///circles/group"));
  startActivity(intent);
```

