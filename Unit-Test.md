Android单元测试配置步骤：
* 在AndroidManifest.xml中添加如下配置：
```
    </application>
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