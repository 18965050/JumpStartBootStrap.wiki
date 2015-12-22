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

##Navs
* `nav`结合`nav-tabs`或`nav-pills`来展示导航
* 使用`nav-stacked`来展示竖状的导航

##NavBar
navbar是BooStrap中一个非常灵活的样式, 可以和很多其他的样式相结合
如下的一段代码:
```
    <div class="navbar navbar-default">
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
    </div>
```

最终展现结果为:
![panel](attachment/img/navbar.png)

***
##Breadcrumb
`breadcrumb`指的是面包屑导航,用在`<ol>`和`<li>`样式中
![panel](attachment/img/breadcrumb.png)

# StandOut
##Label
|  样式    | 颜色     |
| :----------- | :----------: |
| `label-default` | gray |
| `label-primary` | dark blue |
| `label-success` | green |
| `label-info` | light blue |
| `label-warning` | orange |
| `label-danger` | red |
[label颜色分类] 

***
##Button
|  样式    | 颜色     |
| :----------- | :----------: |
| `btn-default` | white |
| `btn-primary` | dark blue |
| `btn-success` | green |
| `btn-info` | light blue |
| `btn-warning` | orange |
| `btn-danger` | red |
[Button颜色分类] 

|  样式    | 大小     |
| :----------- | :----------: |
| `btn-lg` | 大 |
| `btn-sm` | 小 |
| `btn-xs` | 极小 |
[Button尺寸分类] 

***
##Glyphicons
glyphicon用来展示小图标,实际上使用样式来进行展现, 并不是真正的图片
可在[http://glyphicons.com](http://glyphicons.com "glyphicons网站")上查看所有的glyphicons

***
##Wells
`well`样式用于在文本上加一边框, 用于提示或突出的作用

|  样式    |   大小    |
| :----------- | :----------: |
| none | 默认 |
| `well-lg` | 大 |
| `well-sm` | 小 |
[well尺寸分类] 

***
##Badges
`badge`样式和`label`样式类似, 只不过label是长方形, 而badge是圆角样式

#Forms
##Basic Form
`form`和`form-group`样式

![panel](attachment/img/basic-form.png)

***
##Horizontal Form
将`form`替换为`form-horizontal`,即变成horizontal form

![panel](attachment/img/horizontal-form.png)

***
##Inline Form
inline form将所有form元素放在一行, 其样式为`form-inline`

![panel](attachment/img/inline-form.png)

***
##Helpers
BootStrap对表单input元素有一些颜色和尺寸样式:

|  样式    |   颜色    |
| :----------- | :----------: |
| `has-success` | green |
| `has-warning` | orange |
| `well-sm` | red |
[input元素颜色样式] 


|  样式    |   大小    |
| :----------- | :----------: |
| none | 默认 |
| `input-lg` | 大 |
| `input-sm` | 小 |
[input元素尺寸分类]



