Facebook推出的Stetho，官网 http://facebook.github.io/stetho/

### 集成步骤：
* 引入依赖包
```
 compile 'com.facebook.stetho:stetho:1.3.1'
```
* 初始化
```
 public class MyApplication extends Application {
   public void onCreate() {
     super.onCreate();
     Stetho.initializeWithDefaults(this);
   }
 }
```

运行App, 打开Chrome输入chrome://inspect/#devices（别忘了用数据线把手机和电脑连起来哦）
### 通过Stetho来实现，chrome调试Android网络请求。
具体看官网实现；

### 额外
 如果要只在Debug编译引入库，两种方式：
1. 使用放射调用类；和   zroTestCompile 'com.facebook.stetho:stetho:1.5.0'
2. 使用  空包方式:    releaseCompile 'com.antfortune.freeline:runtime-no-op:0.8.3'
