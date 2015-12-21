## 什么是栅格系统
BootStrap中一行(row)分为**12**个列(Column), 页面布局一般放在`<div class=container>`中

##column不同尺寸说明
* col-xs: 屏幕宽度<768px的设备
* col-sm: 768px<=屏幕宽度<992px的设备
* col-md: 992px<=屏幕宽度<1200px的设备
* col-lg:  屏幕宽度>=1200px的设备

***
* 不同的column尺寸可以放在同一个class中, 已经设备宽度尺寸不同而自行适配
* 当一个row中12个column都已经被占满时, column会自动放入下一行(row)中

***
* column中也可以在嵌套row和column样式, 形成嵌套column

***
* offset-column: column支持`col-(xs|sm|md|lg)-offset-*`的样式,指从左开始跳过的栅格数

***
* column支持如下两种reorder方式:
    1. `col-(xs|sm|md|lg)-push-*`: 从左向右移动
    2. `col-(xs|sm|md|lg)-pull-*`: 从右向左移动
