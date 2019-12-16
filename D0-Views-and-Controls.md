> 源码释义 

# 视图和控件 

在屏幕上显示内容并处理用户交互。

## 概述

视图和控件是应用程序用户界面的可视化构建区块。使用它们在屏幕上显示应用程序的内容。视图可表示文本、图像、形状、自定义绘图以及所有这些内容的组合。控件允许用户使用一致的API与其相应的平台和上下文进行交互。

使用指定其视觉关系和层次结构的容器合并视图。使用名为修饰符`modifiers`的方法自定义内置视图和为应用程序创建的视图的显示、行为和交互。

将修饰符`modifiers`应用于视图和控件：

* 控制视图的大小、位置和外观属性。

* 响应轻触、手势和其他用户交互。

* 支持拖拽操作。

* 自定义动画和转场。

* 设置样式首选项和其他环境数据。

有关如何使用视图和控件的其他信息，请参见人机界面指南。

## 话题

### 摘要

[```protocol View```]()

用来表示SwiftUI的视图类型。

[Creating and Combining Views](https://github.com/ly918/SwiftUI-Chinese-Documents/wiki/01-Creating-And-Combining-Views)

本教程将指导您构建地标，这是一个iOS应用程序，用于发现和共享您喜欢的地方。您将首先构建显示地标的详情视图。

[Working with UI Controls](https://github.com/ly918/SwiftUI-Chinese-Documents/wiki/02-Working-with-UI-Controls)

在地标应用程序中，用户可以创建个人简介来表达他们的个性。为了让用户能够更改他们的个人简介，您将添加一个编辑模式并设计首选项页面。