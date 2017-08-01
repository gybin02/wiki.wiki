### 打包Library AAR 到自定义的Maven,Nexus版本；
#### 配置 gradle.properties
```
POM_ARTIFACT_ID=rocket
GROUP_ID=com.meiyou.plugin

#打包版本
COMPONENT_VERSION=0.0.1-SNAPSHOT
```
#### 配置 build.gradle
```
apply from:rootProject.file('mvn.gradle')
```
### 打包到Bintray.com 的 JcCenter中；
1.最新的打包方法： 
http://www.jianshu.com/p/6a6eca8c24c4

根目录build添加
```groovy
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:2.2.2'
        classpath 'com.novoda:bintray-release:0.3.4'
    }
}
```
需要上传Library的build添加
```
apply plugin: 'com.novoda.bintray-release'

...

publish {
    userOrg = 'gybin02'      //bintray注册的用户名
    groupId = 'com.meiyou.framework'         //compile引用时的第1部分groupId
    artifactId = 'jet'     //compile引用时的第2部分项目名
    publishVersion = '1.0.0'    //compile引用时的第3部分版本号,不支持打SNAPSHOT
    desc = 'This is a okhttp3 extend library'
    website = 'https://github.com/gybin02/jet'
}
```
最后打开Termainal执行命令
```
./gradlew clean build bintrayUpload -PbintrayUser=BINTRAY_USERNAME -PbintrayKey=BINTRAY_KEY -PdryRun=false
```

#### 可能遇到的问题：
 * 提示 Daemon Process无法起来，是由于adb 还没有启动： 可以点击下运行工具条的运行按钮；
 * 提示： gradlew: Permission Denied； 需要加上： chmod +x gradlew
 * 提示：打包版本号不支持 SNAPSHOT；需要用正式版本
 * 提示JavaDoc任务失败。我遇到是是 找不到 supportV4 的包； 奇怪的是，我的代码是有引入
解决方法：打包的库工程的Gradle配置： javadoc，配上忽略参数；failOnError，
```groovy
task javadoc(type: Javadoc) {
  source = android.sourceSets.main.java.srcDirs
  classpath += project.files(android.getBootClasspath().join(File.pathSeparator))
  failOnError false
  options.encoding "UTF-8"
  options.charSet 'UTF-8'
}
//如果还是不行直接去掉javadoc 这个task:
//在 Project 的 build.gradle 中加入以下代码：
tasks.getByPath(":要上传的库Model名称:mavenAndroidJavadocs").enabled = false
// 加上 --debug 可以查看所有的 Javadoc 错误信息， 比如：这种写法会报错： @author zhengxiaogin <gybbin02@gmail.com>
```
* 提示 Could not create package :  gybin02/maven/Jet ； 是因为第一次 需要新在 bintray 建立一个Repo，比如maven。需要跟gradle 里面的配置一样；
* 提示 bintrayUpload 无法找到，是因为 这个任务在 库工程里需要变成：  
```
./gradlew :jet_router:bintrayUpload -PbintrayUser=gybin02 -PbintrayKey=“Key” -PdryRun=false
```
*  提示 BintrayUpload成功，但是 查看后台并没有发现已经上传的库，可能是由于： bintray 的账号限制，一天只能传两个库。

#### 小提示： 使Android Studio打出来的AAR包，带有源代码注释：

1. 在打包的mvn.gradle 文件里面：新增
```
task androidSourcesJar(type: Jar) {
    classifier = 'sources'
    from android.sourceSets.main.java.sourceFiles
}

artifacts {
    archives androidSourcesJar
}

```

#### bintrayUpload 上传成功后，需要去后台提交审核；