#Extending Functionality

## DropDown
drpdown一般构成代码
```
<div class="dropdown">
    <a data-toggle="dropdown" data-target="#" href="http://www.google.com">
        Dropdown <span class="caret"></span><!--<span class=" glyphicon glyphicon-chevron-down"></span>-->
    </a>
    <ul class="dropdown-menu">
        <li><a href="#">Link 1</a></li>
        <li><a href="#">Link 2</a></li>
        <li><a href="#">Link 3</a></li>
        <li><a href="#">Link 4</a></li>
    </ul>
</div>
```

![panel](attachment/img/dropdown.png)

dropdown也可和nav样式结合, 行程导航下拉菜单
```
<ul class="nav nav-pills">
    <li class="active"><a href="#">Home</a></li>
    <li class="dropdown">
        <a data-toggle="dropdown" data-target="#" href="http://www.google.com">
            Profile <span class="caret"></span>
        </a>
        <ul class="dropdown-menu">
            <li><a href="#">Link 1</a></li>
            <li><a href="#">Link 2</a></li>
            <li><a href="#">Link 3</a></li>
            <li><a href="#">Link 4</a></li>
        </ul>
    </li>
    <li><a href="#">Messages</a></li>
</ul>
```

![panel](attachment/img/dropdown-navpill.png)

***
dropdown也可和jQuery相结合, 比如如下代码:
```
<script type="text/javascript">
	$(document).ready(function(){
		$('.myDropdownHandle').dropdown('toggle');
});
</script>
```
给myDropdownHandle添加切换dropdown的功能

***
dropdown还有些事件回调函数:

|   事件   | 说明     |
| :----------- | :----------: |
| `show.bs.dropdown` | 下拉菜单将要打开时触发 |
| `shown.bs.dropdown` | 下拉菜单打开后触发 |
| `hide.bs.dropdown` | 下拉菜单将要关闭时触发 |
| `hidden.bs.dropdown` | 下拉菜单关闭后触发 |
[dropdown事件] 

##Alert
alert其提示作用, 具有如下颜色样式

|   样式   | 颜色     |
| :----------- | :----------: |
| `alert-success` | green |
| `alert-info` | dark blue |
| `alert-warning` | orange |
| `alert-danger` | red |
[alert颜色分类] 

alert也可以和button结合, 形成一个可关闭的提示条
```
<div class="alert alert-success alert-dismissable">
    <button type="button" class="close" data-dismiss="alert">&times;</button>
    Amount has been transferred successfully.
</div>
```
![panel](attachment/img/alert-button.png)

***
alert和jQuery相结合,比如如下代码:
```
$(".alert").alert('close'); //关闭alert
```

alert具有如下事件回调函数

|   事件   | 说明     |
| :----------- | :----------: |
| `close.bs.alert` | alert将要关闭时时触发 |
| `closed.bs.alert` | alert关闭后时触发 |
[alert事件] 

##Buttons
button具有一些尺寸样式: `btn-lg`,`btn-default`,`btn-xs`等等.

button和`btn-group`样式,以及checkbox或radio input控件相结合, 可模拟出原生的checkbox或radio的功能. 
例如:
```
<!-- btn-group with checkbox -->
<div class="btn-group" data-toggle="buttons">
    <label class="btn btn-default">
        <input type="checkbox"> Option 1
    </label>
    <label class="btn btn-default">
        <input type="checkbox"> Option 2
    </label>
    <label class="btn btn-default">
        <input type="checkbox"> Option 3
    </label>
</div>

<!-- btn-group with radio -->
<div class="btn-group" data-toggle="buttons">
    <label class="btn btn-info">
        <input type="radio" name="options"> Option 1
    </label>
    <label class="btn btn-info">
        <input type="radio" name="options"> Option 2
    </label>
    <label class="btn btn-info">
        <input type="radio" name="options"> Option 3
    </label>
</div>
```
产生如下效果:

![panel](attachment/img/btn-group.png)

#Managing Content
##ScrollSpy
scrollspy由两部分组成: navbar和content.在navbar中点击某个连接, 则相应的content将会scroll到屏幕中.
scrollspy js函数为: 
```
$('.scrollspy-example').scrollspy({ target: '#navbarExample' }); //绑定到某个navbar上
$('.scrollspy-example').scrollspy("refresh"); //scrollspy区域变动时进行刷新, 重新计算scroll
```

##Tabs
`nav-tab`样式可以和`tab-content`样式相结合, 做成tab页面:
```
<!-- Nav tabs -->
<ul class="nav nav-tabs">
    <li class="active"><a href="#home" data-toggle="tab">Home</a></li>
    <li><a href="#profile" data-toggle="tab">Profile</a></li>
    <li><a href="#messages" data-toggle="tab">Messages</a></li>
    <li><a href="#settings" data-toggle="tab">Settings</a></li>
</ul>

<!-- Tab panes -->
<div class="tab-content">
    <div class="tab-pane fade in active" id="home">
        <h3>The home</h3>
    </div>
    <div class="tab-pane fade" id="profile">
        <h3>The profile</h3>
    </div>
    <div class="tab-pane fade" id="messages">
        <h3>Messages central</h3>
    </div>
    <div class="tab-pane fade" id="settings">
        <h3>Setting panel</h3>
    </div>
</div>
```


![panel](attachment/img/nav-tabs.png)

在`tab-pane`样式后添加`fade in active`, `fade`等样式可实现淡入淡出的效果

|   事件   | 说明     |
| :----------- | :----------: |
| `show.bs.tab` | tab页面将要打开时触发 |
| `shown.bs.tab` | tab页面打开后触发 |
[tabs事件] 

##Collapse
collapse样式即我们通常说的"手风琴(accordion)", 一般结合`panel-group`和`panel`样式一起使用.
```
<!-- Collapse -->
<div class="panel-group" id="accordion">
    <!-- Panel 1 -->
    <div class="panel panel-default">
        <div class="panel-heading">
            <h4 class="panel-title">
                <a data-toggle="collapse" data-parent="#accordion" href="#collapseOne">
                    Collapsible Group Item #1
                </a>
            </h4>
        </div>
        <div id="collapseOne" class="panel-collapse collapse in">
            <div class="panel-body">
                Lorem ipsum dolor sit amet, consectetur ...
            </div>
        </div>
    </div>
    <!-- Panel 2 -->
    <div class="panel panel-default">
        <div class="panel-heading">
            <h4 class="panel-title">
                <a data-toggle="collapse" data-parent="#accordion" href="#collapseTwo">
                    Collapsible Group Item #2
                </a>
            </h4>
        </div>
        <div id="collapseTwo" class="panel-collapse collapse">
            <div class="panel-body">
                Lorem ipsum dolor sit amet, consectetur ...
            </div>
        </div>
    </div>
    <!-- Panel 3 -->
    <div class="panel panel-default">
        <div class="panel-heading">
            <h4 class="panel-title">
                <a data-toggle="collapse" data-parent="#accordion" href="#collapseThree">
                    Collapsible Group Item #3
                </a>
            </h4>
        </div>
        <div id="collapseThree" class="panel-collapse collapse">
            <div class="panel-body">
                Lorem ipsum dolor sit amet, consectetur ...
            </div>
        </div>
    </div>
</div>
```

![panel](attachment/img/collapse.png)

collapse js函数为:
```
$('.collapse').collapse({	//所有panel均打开, 不关闭
toggle: false
});

$('.collapse').collapse('toggle');		//开启切换打开/关闭功能
$('.collapse').collapse('show');		//打开
$('.collapse').collapse('hide');		//关闭
```

|   事件   | 说明     |
| :----------- | :----------: |
| `show.bs.collapse` | tab页面将要展开时触发 |
| `shown.bs.collapse` | tab页面展开后触发 |
| `hide.bs.collapse` | tab页面将要折叠时触发 |
| `hidden.bs.collapse` | tab页面折叠后触发 |
[collapse事件] 

##Tooltip
`tooltip`样式一般用在web控件上, 当鼠标`mouse over`或`click`时进行冒泡提示
如下的一段代码:
```
<!--tooltip-->
<button type="button" class="btn btn-default tooltipButton"
        data-toggle="tooltip" data-placement="bottom" title="I am a Bootstrap button">Who am I?
</button>

<script type="text/javascript">
$(document).ready(function(){
	$('.tooltipButton').tooltip();
});
</script>
```
将在按钮`mouse over`事件展示tooltip

![panel](attachment/img/tooltip.png)

tooltip js函数:
```
var options = {
	animation : true, 				// 动画
	html: true,		  				// 是否作为html解析
    placement: top,  				// 放置位置. top,bottom, left, right
	selector: a[class='btn'],		// 一般用在容器中,特别指定容器中的某个元素触发
	title:'helloworld',				// 标题
	trigger:'hover'					// 何时触发. click, focus, hover 和 manual
};
$(".tooltipButton").tooltip(options);
```

|   事件   | 说明     |
| :----------- | :----------: |
| `show.bs.tooltip` | tooltip将要显示时触发 |
| `shown.bs.tooltip` | tooltip显示后触发 |
| `hide.bs.tooltip` | tooltip将要关闭时触发 |
| `hidden.bs.tooltip` | tooltip关闭后触发 |
[tooltip事件] 

##Popovers
`popover`样式和`tooltip`很像:
```
<!-- popover -->
<button type="button" class="btn btn-danger popoverButton" data-toggle="popover" data-placement="bottom" data-content="Lorem Ipsum Donor."
        title="This is a demo popover">
    Click Me!
</button>
```
当点击button是,展示如下:

![panel](attachment/img/popover.png)

popover js函数:
```
var options = {
    animation: true,		//动画
    placement: "right"		//显示位置.
};
$('.popoverButton').popover(options);
```

|   事件   | 说明     |
| :----------- | :----------: |
| `show.bs.popover` | popover将要显示时触发 |
| `shown.bs.popover` | popover显示后触发 |
| `hide.bs.popover` | popover将要关闭时触发 |
| `hidden.bs.popover` | popover关闭后触发 |
[popover事件] 

#Getting Fancy
##Carousel
carousel就是我们经常看到的"幻灯片"
```
<!-- carousel -->
<div id="bestCarsCarousel" class="carousel slide"
     data-ride="carousel">
    <!-- Indicators -->
    <ol class="carousel-indicators">
        <li data-target="#bestCarsCarousel" data-slide-to="0"
            class="active"></li>
        <li data-target="#bestCarsCarousel" data-slide-to="1"></li>
        <li data-target="#bestCarsCarousel" data-slide-to="2"></li>
    </ol>
    <!-- Wrapper for slides -->
    <div class="carousel-inner">
        <div class="item active">
            <img src="images/car1.jpg" width="100%">
            <div class="carousel-caption">
                <h3>Car 1</h3>
                <p>Lorem ipsum dolor sit amet, consectetur ...</p>
            </div>
        </div>
        <div class="item">
            <img src="images/car2.jpg" width="100%">
            <div class="carousel-caption">
                <h3>Car 2</h3>
                <p>Lorem ipsum dolor sit amet, consectetur ...</p>
            </div>
        </div>
        <div class="item">
            <img src="images/car3.jpg" width="100%">
            <div class="carousel-caption" >
                <h3>Car 3</h3>
                <p>Lorem ipsum dolor sit amet, consectetur ...</p>
            </div>
        </div>
    </div>
    <!-- Controls -->
    <a class="left carousel-control" href="#bestCarsCarousel"
       data-slide="prev">
        <span class="glyphicon glyphicon-chevron-left"></span>
    </a>
    <a class="right carousel-control" href="#bestCarsCarousel"
       data-slide="next">
        <span class="glyphicon glyphicon-chevron-right"></span>
    </a>
</div>
```
![panel](attachment/img/carousel.png)

carousel js函数:
```
var options = {
    interval: 5000,		//幻灯片切换时间间隔
    pause: 'hover',		//暂停触发事件
    wrap: true,			//是否循环
};
$('#bestCarsCarousel').carousel(options);

$('#bestCarsCarousel').carousel('cycle');		//循环播放
$('#bestCarsCarousel').carousel('pause');		//暂停播放
$('#bestCarsCarousel').carousel('number');		//切换时间间隔
$('#bestCarsCarousel').carousel('prev');		//播放前一张
$('#bestCarsCarousel').carousel('next');		//播放后一张
```
|   事件   | 说明     |
| :----------- | :----------: |
| `slide.bs.carousel` | 幻灯片切换前触发 |
| `slid.bs.carousel` | 幻灯片切换后触发 |
[carousel事件] 

##Modals
`modal` 就是我们通常所说的模态对话框
```
<!-- Modal -->
<div class="modal fade" id="myModal">
    <div class="modal-dialog">
        <div class="modal-content">
            <!-- Modal Header -->
            <div class="modal-header">
                <button type="button" class="close"
                        data-dismiss="modal">&times;</button>
                <h4 class="modal-title">Welcome Back!</h4>
            </div>
            <!-- Modal Body -->
            <div class="modal-body">
                <h1>Hello Readers!</h1>
            </div>
            <!-- Modal Footer -->
            <div class="modal-footer">
                <button type="button" class="btn btn-default"
                        data-dismiss="modal">Close</button>
                <button type="button" class="btn btn-primary">
                    Save changes</button>
            </div>
        </div>
    </div>
</div>

<button class="btn btn-primary btn-lg" data-toggle="modal"
        data-target="#myModal">
    Launch modal
</button>
```
当点击button是, 出现如下对话框:

![panel](attachment/img/modal.png)

modal js函数:
```
var options = {
    backdrop: true,			//true: dark transparent; false: opaque 
    keyboard: false,		//键盘事件(比如Esc)是否有效
    show: true,				//是否显示
    remote: false			// modal-body内容是否由remote产生
}
$("#myModal").modal(options);
```

|   事件   | 说明     |
| :----------- | :----------: |
| `show.bs.modal` | 对话框打开前触发 |
| `shown.bs.modal` | 对话框打开后触发 |
| `hide.bs.modal` | 对话框关闭前触发 |
| `hidden.bs.modal` | 对话框关闭后触发 |
| `loaded.bs.modal` | remote内容加载时触发 |
[modall事件] 
