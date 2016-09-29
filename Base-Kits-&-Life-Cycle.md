* [四大基本组件](http://www.cnblogs.com/bravestarrhu/archive/2012/05/02/2479461.html) (Activity, Service, Content Provider, BroadcastReceiver)

## 1.基础知识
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
</receiver>
动态注册（一般在Activity可交互时onResume()内注册BroadcastReceiver）：
IntentFilter intentFilter=new IntentFilter("android.provider.Telephony.SMS_RECEIVED");
registerReceiver(mBatteryInfoReceiver ,intentFilter);
//反注册
unregisterReceiver(receiver);
```

注意：
> 1.生命周期只有十秒左右，在 onReceive() 内执行超过10s的任务，会报错ANR(Application No Response)。对于耗时的任务,可通过发送 Intent 给 Service, 由Service 来完成。此时禁止使用子线程，因为 BroadcastReceiver 的生命周期很短,若接收器在子线程结束前结束，BroadcastReceiver 的所在进程很容易在系统需要内存时被优先杀死, 因为它属于空进程 (没有任何活动组件的进程)。如果它的宿主进程被杀死, 那么正在工作的子线程也会被杀死，因此此时采用子线程不可靠。

> 2.动态注册广播接收器会随对应Activity的关闭而失效。静态注册不存在此情况，无论app本身是否启动，只要设备开启，广播接收器就开着。系统常见广播Intent, 如开机启动、电池电量变化、时间改变等广播


**[3]. Service 服务**

一个Service 是一段长生命周期的，没有用户界面的程序，可以用来开发如监控类程序、音频的后台播放类程序。
在音频播放器中，可以用Context.startService()启动一个service，保持音频后台播放。同时，系统将保持该service 一直执行，直到其运行结束。也可以用Context.bindService()连接到一个service 上（若此service尚未运行，则启动它）。连接一个service之后，便可通过service的接口与它通讯。如音频播放器的暂停、重播等。

操作步骤：
> 1. 继承service类
> 2. 在AndroidManifast.xml的<application>节点添加配置：<service name=".SMSService"/>
> 3. 通过Contex.startService()或Contex.bindService()启动服务

通过startService()方法启动的服务与调用者无关，即调用者关闭，服务仍可运行，除非用Context.stopService()终止服务，此时系统会调用onDestory()。用此方法启动时，服务首次启动系统先调用服务的onCreate()-->onStart()，若服务已启动再次调用只会触发onStart()方法

使用bindService()启动的服务与调用者绑定,只要调用者关闭服务就终止,使用此方法启动时,服务首次启动系统先调用服务的onCreate()-->onBind(),如果服务已经启动再次调用不会再触发这2个方法,调用者退出时系统会调用服务的onUnbind()-->onDestory(),想主动解除绑定可使用Context.unbindService(),系统依次调用onUnbind()-->onDestory();


**[4]. Content Provider内容提供者**

用于将一个应用程序A的指定数据集提供给其他应用程序B，应用B可通过ContentResolver类从内容提供者中获取或存入数据。(相当于在应用外包了一层壳)适用于多应用程序间共享数据的场景。例如，访问通讯录数据，将其存储在一个内容提供者中。优点是：统一数据访问方式。

使用Content Provider对外共享数据的步骤：
> 1.继承ContentProvider类并根据需求重写相关方法（具体参见demo）
> 2.在AndroidManifest.xml中使用<provider>对ContentProvider进行配置注册(内容提供者注册它自己就像网站注册域名),ContentProvider采用authoritie(原意授权,可理解为域名)作为唯一标识,方便其他应用能找到，示例如下
```
<application
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name" >
        <!-- authorities属性命名建议:公司名.provider.SomeProvider-->
        <provider android:name=".PersonProvider" android:authorities="com.bravestarr.provider.personprovider"/>
         ...
</application>
```


**[5]. 总结**

1>    4大组件的注册

4大基本组件都需要注册才能使用,每个Activity、service、Content Provider内容提供者都需要在AndroidManifest文件中进行配置AndroidManifest文件中未进行声明的activity、服务以及内容提供者将不为系统所见，从而也就不可用，而BroadcastReceive广播接收者的注册分静态注册（在AndroidManifest文件中进行配置）和通过代码动态创建并以调用Context.registerReceiver()的方式注册至系统。需要注意的是在AndroidManifest文件中进行配置的广播接收者会随系统的启动而一直处于活跃状态,只要接收到感兴趣的广播就会触发（即使程序未运行）

AndroidManifest文件中进行注册格式如下：

<activity>元素的name 属性指定了实现了这个activity 的Activity 的子类。icon 和label 属性指向了包含展示给用户的此activity 的图标和标签的资源文件。

<service> 元素用于声明服务

<receiver> 元素用于声明广播接收器

<provider> 元素用于声明内容提供者

2>   4大组件的激活

• 容提供者的激活：当接收到ContentResolver 发出的请求后，内容提供者被激活。而其它三种组件──activity、服务和广播接收器被一种叫做intent 的异步消息所激活

• Activity的激活通过传递一个Intent 对象至Context.startActivity()或Activity.startActivityForResult()以载入（或指定新工作给）一个activity。相应的activity 可以通过调用getIntent() 方法来查看激活它的intent。如果它期望它所启动的那个activity 返回一个结果，它会以调用startActivityForResult()来取代startActivity()。比如说，如果它启动了另外一个Activity 以使用户挑选一张照片，它也许想知道哪张照片被选中了。结果将会被封装在一个Intent 对象中，并传递给发出调用的activity 的onActivityResult() 方法。

• 服务的激活可以通过传递一个Intent 对象至Context.startService()或Context.bindService()前者Android 调用服务的onStart()方法并将Intent 对象传递给它，后者Android 调用服务的onBind()方法将这个Intent 对象传递给它

• 发送广播可以通过传递一个Intent 对象至给Context.sendBroadcast() 、

Context.sendOrderedBroadcast()或Context.sendStickyBroadcast()Android 会调用所有对此广播有兴趣的广播接收器的onReceive()方法，将intent 传递给它们

3>   四大组件的关闭

内容提供者仅在响应ContentResolver 提出请求的时候激活。而一个广播接收器仅在响应广播信息的时候激活。所以，没有必要去显式的关闭这些组件。

Activity关闭：可以通过调用它的finish()方法来关闭一个activity

服务关闭：对于通过startService()方法启动的服务要调用Context.stopService()方法关闭服务，使用bindService()方法启动的服务要调用Contex.unbindService ()方法关闭服务

