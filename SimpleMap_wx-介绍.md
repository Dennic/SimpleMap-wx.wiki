### SimpleMap-wx 是 Android 自定义地图控件 SimpleMap 的微信小程序移植+重制版。

<br>

开发初衷因为最近的项目需要在微信小程序上显示室内地图，而微信小程序本身不能满足我们的需求，正好在前不久我刚完成了一个 Android 上的室内矢量地图自定义控件 SimpleMap，所以就决定参考之前的结构将代码移植到小程序上。

<br>

Simplemap-wx 的主要目标是要实现瓦片地图的显示，另外因为小程序 Canvas 位于最顶层，会覆盖其他的组件，所以 SimpleMap-wx 还额外实现了一些 UI 交互小部件（如按钮等）。

<br>

> SimpleMap 组件实际使用案例：
> 
> 微信小程序“小恐龙课程表” —— 校园地图功能
>
> [无法加载动图？点击这里](http://7xs16i.com1.z0.glb.clouddn.com/GIF-180504_111653.gif)<br/>
> ![演示动图](http://7xs16i.com1.z0.glb.clouddn.com/GIF-180504_111653.gif)