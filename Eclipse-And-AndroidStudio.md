### 1.Eclipse工程导入Android Studio
```
    Android Studio可以兼容现有Eclipse工程，将Eclipse工程导入Android Studio步骤如下：
<1>. 升级ADT及其相关依赖到最新
<2>. 选中目标工程-->右键-->选择Export-->选择Android-->选择Generate Gradle Build Files；
     会在本地生成Android Studio可识别的build.gradle文件
<3>. 打开Android Studio，选择File-->New-->Import Project-->选择要导入的工程-->完成导入。
     其中，<2>为可选操作。
<4>. 进行后续开发工作。
```

### 2.Android Studio工程导入Eclipse
```
    Android Studio工程无法直接导入Eclipse。二者基本对应关系如下(Studio的Project模式)：
    * studio项目中app/src/main目录是Eclipse工程所需资料
    * studio项目的main/java    --> eclispe项目的src目录代码
    * studio项目的main/jniLibs --> eclispe项目的libs目录库
    * studio项目的main/res     --> eclispe项目的res目录
    * studio项目的main/assets  --> eclispe项目的assets目录
    * studio项目的main/AndroidManifest.xml--> eclispe项目的AndroidManifest.xml
    * studio的第三方jar包在External Libraries下
    替换步骤如下：
<1>. 在Eclipse中新建同名空工程，将相关资源复制到对应目录下。
<2>. Alt + Enter, 选择sdk api 版本;
<3>. Eclipse 右键 --> android tools --> fix;
<4>. Eclipse --> project --> clean project完成
```

### 3.Eclipse 与 Android Studio的常用功能的区别
```
<1>. Eclipse中一个Project是一个工程，而Studio和Intellij一样，代表一个工作空间，
    即：Eclipse的Workspace == Studio和Intellij的Project
<2>. Eclipse的Project == Studio和Intellij的Module
<3>. Eclipse编辑后需手动保存，Studio和Intellij会自动保存
<4>. 二者的目录结构不一样，具体的可以去自行比对
<5>. 对于界面底部的日志查看方式，也存在一定的差异
```