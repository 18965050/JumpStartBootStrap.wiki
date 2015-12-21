# Page Component

##Page Header
`page-header`样式一般放在`<div>`标签中

***
##Panel
![panel](attachment/img/panel.png)

panel由三部分组成:

* `panel-head`: 面板头
* `panel-body`: 面板主体
* `panel-footer`: 面板尾
panel中每部分都是可选的


|  样式    | 颜色     |
| :----------- | :----------: |
| `panel-primary` | dark blue |
| `panel-success` | green |
| `panel-info` | sky blue |
| `panel-warning` | yellow |
| `panel-danger` | red |
[panel颜色分类]

***
##Media
Media一般用在图片或动画与文字相结合的地方. 比如user profile说明等等. `pull-left`或`pull-right`来说明media放置位置
media包含两部分内容:

* `media-object`:比如图片或video
* `media-body`: 主体. 又包含`media-heading`样式和实际内容(textual content)

media也可以进行嵌套
![panel](attachment/img/nested-media.png)

***
##Thumbnails
thumbnail一般用于图片或视屏, 外面加了个可编辑的框子
thumbnail也可以包含标题(`caption`)

![panel](attachment/img/thumbnail.png)

***
##List Group
`list-group`一般和`list-group-item`样式一起使用,用于`<ul>`,`<li>`或`<div>`标签
`list-group`也可结合`badge`样式来显示数字

|  样式    | 颜色     |
| :----------- | :----------: |
| `list-group-item-success` | green |
| `list-group-item-info` | sky blue |
| `list-group-item-warning` | yellow |
| `list-group-item-danger` | red |
[list-group-item颜色分类] 

***
#Navigation Component

##navs
* `nav`结合`nav-tabs`或`nav-pills`来展示导航
* 使用`nav-stacked`来展示竖状的导航

##navbar
navbar是BooStrap中一个非常灵活的样式, 可以和很多其他的样式相结合
如下的一段代码:
<pre>
`<div class="navbar navbar-default">
         <div class="container-fluid">
             <div class="navbar-header">
                 <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#mynavbar-content">
                     <span class="icon-bar"></span>
                     <span class="icon-bar"></span>
                     <span class="icon-bar"></span>
                 </button>
                 <a class="navbar-brand" href="#">SitePoint</a>
             </div>
             <div class="collapse navbar-collapse" id="mynavbar-content">
                 <ul class="nav navbar-nav">
                     <li class="active"><a href="#">Home</a></li>
                     <li><a href="#">About</a></li>
                     <li><a href="#">Pricing</a></li>
                     <li><a href="#">Contact</a></li>
                     <li><a href="#">Feedback</a></li>
                     <li class="dropdown">
                         <a href="#" class="dropdown-toggle" data-toggle="dropdown">About <b class="caret"></b></a>
                         <ul class="dropdown-menu">
                             <li><a href="#">Board of Members</a></li>
                             <li><a href="#">Developers Team</a></li>
                             <li><a href="#">Designing Team</a></li>
                             <li class="divider"></li>
                             <li><a href="#">Investors</a></li>
                             <li><a href="#">Share holders</a></li>
                         </ul>
                     </li>
                 </ul>
             </div>
         </div>
     </div>`
</pre>
最终展现结果为:
![panel](attachment/img/navbar.png)

***
##Breadcrumb
`breadcrumb`指的是面包屑导航,用在`<ol>`和`<li>`样式中
![panel](attachment/img/breadcrumb.png)
