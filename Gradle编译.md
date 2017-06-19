#### 功能： 使Android Studio打出来的AAR包，带有源代码注释：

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