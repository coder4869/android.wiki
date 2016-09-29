介绍下列常用对象的生命周期
* [四大基本组件](http://www.cnblogs.com/bravestarrhu/archive/2012/05/02/2479461.html) (Activity, Service, Content Provider, BroadcastReceiver)
<p>
[1]. Activity
    通常与屏幕一对一，处理用户交互事务。Activity之间通过Intent进行通信。在Intent的描述结构中，有两个最重要的部分：动作和对应数据。
典型动作类型：MAIN（activity的门户）、VIEW、PICK、EDIT 等。对应数据以URI形式表示，如：要查看一个人的联系方式，需要创建一个动作类型为VIEW 的intent，以及一个表示这个人的URI。
</p>