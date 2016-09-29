UI适配影响因素:屏幕尺寸（屏幕的像素宽度及像素高度）和屏幕密度。

### 1.基本概念：
* 分辨率：整个屏幕的像素数目，为了表示方便一般用屏幕的像素宽度（水平像素数目）乘以像素高度表示，如1280x720，但分辨率为1280x720的屏幕，像素宽度不一定为1280
* 屏幕密度：表示单位面积内的像素个数，通常用dpi为单位，即每英寸多少个像素点
* px：长度单位，以具体像素为单位
* dp：长度单位，与具体屏幕密度无关，显示的时候根据具体平台屏幕密度的不同最终转换为相应的像素长度，具体转换规则是: 1dp = （目标屏幕密度/标准密度）*px,标准密度为160dpi，例如，1dp长度在密度为160dpi的平台表示一个像素的长度，而在240dpi的平台则表示1.5个像素的长度
* 屏幕尺寸：屏幕的大小，通常用屏幕对角线的长度表示
* dpi=(对(屏幕横屏像素的平方+竖屏像素的平方)开平方)/屏幕尺寸

### 2.Android适配机制
* 优先选择满足本平台限定的资源，再找最接近条件的，再找默认（即不加限定），通过选择适合当前平台的资源来完成不同平台的适配。
* 屏幕尺寸：small, normal, large, xlarge, xxlarge 对应表示：小(>=426dpx320dp)，中(>=470dpx320dp)，大(>=640dpx480dp)，超大(>=960dpx720dp)，超超大屏
* 屏幕密度：ldpi, mdpi, hdpi, xhdpi, xxhdpi 对应标准值：120dpi，160dpi，240dpi，320dpi，480dpi


### 3.Android分辨率适配
* 资源包：drawable-ldpi, drawable-mdpi, drawable-hdpi, drawable-xhdpi, drawable-xxhdpi。系统会根据机器的分辨率来分别到这几个文件夹里面去找对应不同density的图片。
* 分辨率与dpi举例："HVGA -- mdpi"(320*480)，"WVGA -- hdpi"(480*800)，"FWVGA -- hdpi"(480*854)，"QHD -- hdpi"，"720P -- xhdpi"，"1080P -- xxhdpi "

在资源目录（res下）后面加上分辨率限定就能为资源指定特定的适用平台，如：命名资源文件夹（res下）为layout-w1280dp-h480dp-240dpi，表示针对屏幕宽度为1024dp，高度为768dp，屏幕密度为240dpi的情况（即1920px*720px, hdpi），屏幕宽/高必须以dp为单位。而layout-xlarge-mdpi表示针对xlarge和mdpi范围内的情况，相对比较粗略。[示例] (https://github.com/coder4869/android/blob/master/2.1Android%E5%B0%BA%E5%AF%B8%E7%B2%97%E7%95%A5%E9%80%82%E9%85%8D.jpg)

### 4.Android横/竖屏适配
在资源目录（res下）后面加上横/竖屏限定就能为资源指定特定的适用平台，如：命名资源文件夹（res下）为layout-port-800x600，表示针对竖屏800x600的情况；创建layout-land-800x600，表示针对横屏800x600的情况。只要将相应文件放到对应文件夹下即可实现自动切换。


### 5.常见分辨率dpi计算结果
***
[1]. 1024*768 - 1638400 - 1280px
> 7inch - 183dpi
> 10inch - 128dpi
> 12inch - 107dpi

1920*1200 - 5126400 - 2264px
7inch - 323dpi
10inch - 226dpi
12inch - 189dpi

1920*1080 - 4852800 - 2203px
7inch - 315dpi
10inch - 220dpi
12inch - 184dpi

1280*800 - 2278400 - 1510px
7inch - 216dpi
10inch - 151dpi
12inch - 126dpi

1280*720 - 2156800 - 1469px
7inch - 210dpi
10inch - 147dpi
12inch - 123dpi