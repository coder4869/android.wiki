***
1.Fragment简介

Fragment依存于Activity，可被当作Activity界面的组成部分，一个Activity可包含多个Fragment。它有自己的生命周期和接收、处理用户的事件，有助于减少Activity的代码量。它可以被动态的添加、替换和移除。其生命周期受Activity影响，二者的生命周期关系如下：
![IMAGE](https://github.com/coder4869/android/blob/master/Activity_fragment_life_cycle.png)
差异方法介绍：
```
onAttach(Activity) : 当Fragment与Activity发生关联时调用。
onCreateView(LayoutInflater, ViewGroup,　Bundle) ：创建该Fragment的视图
onActivityCreated(Bundle)　：　当Activity的onCreate方法返回时调用
onDestoryView()　：与onCreateView想对应，当该Fragment的视图被移除时调用
onDetach() ： 与onAttach相对应，当Fragment与Activity关联被取消时调用
注意：除了onCreateView，其他的所有方法如果被重写了，必须调用父类对于该方法的实现，
```

***
Reference:
[1.Android Fragment真正的完全解析（上）](http://blog.csdn.net/lmj623565791/article/details/37970961)