Android单元测试配置步骤：
* 在AndroidManifest.xml中添加如下配置：
```
    <application>
        //...
        <!-- used for android testing cases -->
        <uses-library android:name="android.test.runner" />
    </application>
   
    <!-- used for android testing cases -->
    <instrumentation 
        android:name="android.test.InstrumentationTestRunner" 
        android:targetPackage="com.cabinet.idcardface">
    </instrumentation>
```
* 添加继承自AndroidTestCase的测试类
* 在测试类中添加测试方法(方法名以test开头，如testFuncA();运行时会自动调用)
* 运行测试案例
```
操作方式为：在测试类编辑界面，右键，选择“Run as”->“Android JUnit Test”即可
```
