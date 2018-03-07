1. 查看依赖： 
./gradlew :period-base:dependencies --configuration compile

在terminal里 执行， compile 用来精简输出，不然会很多。
```groove
./gradlew -q app:dependencies --configuration compile >1.txt

```
类似：
```groove 
./gradlew app:androidDependcies 
```
独立模块依赖。 >1.txt 输出 到文件。
```
./gradlew :acccount:dependencies --configuration compile  >1.txt

```