介绍下列常用对象的生命周期
* [四大基本组件](http://www.cnblogs.com/bravestarrhu/archive/2012/05/02/2479461.html) (Activity, Service, Content Provider, BroadcastReceiver)

**[1]. Activity**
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

**[2]. BroadcastReceiver(广播接收器)**

可以用其接收与与响应特定消息，类似于iOS的通知消息。无用户界面，可调用Activity/Service响应消息或者用NotificationManager通知用户。通知吸引的方式有：闪动背灯、震动、播放声音、在状态栏加持久图标(方便用户打开消息，常用)等。

广播类型:
> - 普通广播，通过Context.sendBroadcast(Intent mIntent)发送
> - 有序广播，通过Context.sendOrderedBroadcast(intent, level)发送的，level是广播级别（可在intentfilter中将priority设为2147483647获取最高优先级），取值 -1000 ~ 1000 , 值越大则优先级越高；广播接收优先级由高到低，同级顺序随机。同级或高级的收到广播后可通过abortBroadcast()方法截断广播，屏蔽其他接收者。
> - 异步广播，通过Context.sendStickyBroadcast(Intent mIntent)发送，还有sendStickyOrderedBroadcast(intent, resultReceiver, scheduler, initialCode, initialData, initialExtras)方法，该方法具有有序广播的特性也有异步广播的特性；发送异步广播要： <uses-permission android:name="android.permission.BROADCAST_STICKY" />权限，接收并处理完Intent后，广播依然存在，直到主动调用removeStickyBroadcast(mIntent)关闭它

发送广播时的intent参数与Contex.startActivity()启动起来的Intent不同, 前者可以被多个订阅它的广播接收器调用,后者只能被一个(Activity或service)调用

监听广播Intent步骤:
> - 创建BroadCastReceiver的子类, 重写onReceive()方法, 广播接收器仅在它执行这个方法时处于活跃状态。当onReceive()返回后，它即为失活状态, 注意:为了保证用户交互过程的流畅, 一些费时的操作要放到线程里, 如类名SMSBroadcastReceiver
> - 注册该广播接收者(有两种方法：程序动态注册和AndroidManifest文件中进行静态注册（系统中注册）)
```
静态注册：
<receiver android:name=".SMSBroadcastReceiver" >
　　<intent-filter android:priority = "2147483647" > <!--最高优先级-->
　　　　<action android:name="android.provider.Telephony.SMS_RECEIVED" />
　　</intent-filter>
</receiver >
动态注册（一般在Activity可交互时onResume()内注册BroadcastReceiver）：
   IntentFilter intentFilter=new IntentFilter("android.provider.Telephony.SMS_RECEIVED");
   registerReceiver(mBatteryInfoReceiver ,intentFilter);
//反注册
   unregisterReceiver(receiver);
```
注意：

> 1.生命周期只有十秒左右，如果在 onReceive() 内做超过十秒内的事情，会报错ANR(Application No Response)，对于比较耗时的工作, 应该通过发送 Intent 给 Service, 由Service 来完成。这里不能使用子线程来解决, 因为 BroadcastReceiver 的生命周期很短, 子线程可能还没有结束BroadcastReceiver 就先结束了。BroadcastReceiver 一旦结束, 此时 BroadcastReceiver 的所在进程很容易在系统需要内存时被优先杀死 , 因为它属于空进程 ( 没有任何活动组件的进程 ). 如果它的宿主进程被杀死 , 那么正在工作的子线程也会被杀死 . 所以采用子线程来解决是不可靠的

> 2. 动态注册广播接收器会随对应Activity的关闭而失效。静态注册不存在此情况，无论app本身是否启动，只要设备开启，广播接收器就开着。系统常见广播Intent, 如开机启动、电池电量变化、时间改变等广播