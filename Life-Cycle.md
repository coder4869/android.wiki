介绍下列常用对象的生命周期
* [四大基本组件](http://www.cnblogs.com/bravestarrhu/archive/2012/05/02/2479461.html) (Activity, Service, Content Provider, BroadcastReceiver)

> **[1]. Activity**
> - 通常与屏幕一对一，处理用户交互事务。Activity之间通过Intent进行通信。在Intent的描述结构中，有两个最重要的部分：动作和对应数据。
典型动作类型：MAIN（activity的门户）、VIEW、PICK、EDIT 等。对应数据以URI形式表示，如：要查看一个人的联系方式，需要创建一个动作类型为VIEW 的intent，以及一个表示这个人的URI。
> - Intent处理具体的请求，intentfilter类设置activity（或IntentReceiver）可以操作的Intent，该设置在AndroidManifest.xml中定义。
```
       <activity
            //设置...
            >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
```
> - 屏幕跳转流程(向前)：Activity调用startActivity(Intent mIntent)方法，系统在定义的IntentFilter中查找对应mIntent, 新Activity接到mIntent通知后运行(完成mIntent的解析)。此机制两大优点：
```
A、Activities 能够重复利用从其它组件中以Intent的形式产生的一个请求；
B、Activities 可以在任何时候被一个具有相同IntentFilter 的新的Activity 取代。
```
AndroidManifest文件中含有如下过滤器的Activity组件为默认启动类当程序启动时系统自动调用它
