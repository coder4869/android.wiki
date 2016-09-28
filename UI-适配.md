UI适配影响因素:屏幕尺寸（屏幕的像素宽度及像素高度）和屏幕密度。

### 1.基本概念：
* 分辨率：整个屏幕的像素数目，为了表示方便一般用屏幕的像素宽度（水平像素数目）乘以像素高度表示，如1280x720，但分辨率为1280x720的屏幕，像素宽度不一定为1280
* 屏幕密度：表示单位面积内的像素个数，通常用dpi为单位，即每英寸多少个像素点
* px：长度单位，以具体像素为单位
* dp：长度单位，与具体屏幕密度无关，显示的时候根据具体平台屏幕密度的不同最终转换为相应的像素长度，具体转换规则是: 1dp = （目标屏幕密度/标准密度）*px,标准密度为160dpi，例如，1dp长度在密度为160dpi的平台表示一个像素的长度，而在240dpi的平台则表示1.5个像素的长度
* 屏幕尺寸：屏幕的大小，通常用屏幕对角线的长度表示

### 2.Android尺寸适配
* 优先选择满足本平台限定的资源，再找最接近条件的，再找默认（即不加限定），通过选择适合当前平台的资源来完成不同平台的适配。
* 屏幕尺寸：small, normal, large, xlarge, xxlarge 对应表示：小(>=426dp*320dp)，中(>=470dp*320dp)，大(>=640dp*480dp)，超大(>=960dp*720dp)，超超大屏
* 屏幕密度：ldpi, mdpi, hdpi, xhdpi, xxhdpi 对应标准值：120dpi，160dpi，240dpi，320dpi，480dpi
* 资源包：drawable-ldpi, drawable-mdpi, drawable-hdpi, drawable-xhdpi, drawable-xxhdpi
* 分辨率与dpi举例："HVGA -- mdpi"，"WVGA -- hdpi "，"FWVGA -- hdpi "，"QHD -- hdpi "，"720P -- xhdpi"，"1080P -- xxhdpi "

在资源目录后面加上上面的限定就能为资源指定特定的适用平台，如：命名资源文件夹（res下）为layout-w1280dp-h480dp-240dpi，表示针对屏幕宽度为1024dp，高度为768dp，屏幕密度为240dpi的情况（即1920px*720px, hdpi），屏幕宽/高必须以dp为单位。而layout-xlarge-mdpi表示针对xlarge和mdpi范围内的情况，相对比较粗略。[示例] (https://github.com/coder4869/android/blob/master/2.1Android%E5%B0%BA%E5%AF%B8%E7%B2%97%E7%95%A5%E9%80%82%E9%85%8D.jpg)

### 3.Android横/竖屏适配
