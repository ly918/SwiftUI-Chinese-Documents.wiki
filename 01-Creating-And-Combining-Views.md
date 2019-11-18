> SwiftUI纲要

# 创建和组织视图

> 本教程将指导您构建一个iOS应用程序——`Landmarks(地标)`，用于发现和分享您喜欢的地方。首先，您将构建显示`Landmark`的详情页面。
>
> 为了布局视图，"地标"使用`stacks`来对`image、text`等组件进行组织和分层。要将地图添加到视图中，需要包含一个标准的`MapKit`组件。当您优化视图的设计时，Xcode提供实时反馈，这样当您修改代码时，就可以看到视图状态的改变。
>
>下载项目文件开始构建此项目，并按照以下步骤操作：
>
> 学习时长：40分钟
>
> [下载示例：CreatingAndCombiningViews.zip](https://docs-assets.developer.apple.com/published/c2c7dffe44/CreatingAndCombiningViews.zip)

# 第一节 创建新项目并浏览画布

创建一个使用SwiftUI的新Xcode项目。浏览画布、预览和SwiftUI模板代码。

> **要在Xcode中预览画布上的视图并与之交互，请确保Mac运行的是macOS Catalina 10.15。**

![](https://github.com/ly918/SwiftUI-Chinese-Documents/blob/master/Resource/create-new-project.gif)

## 第一步 

打开Xcode并在Xcode的启动窗口中单击`Create a new Xcode`项目，或者选择`File>new>project`。

![](https://docs-assets.developer.apple.com/published/86b3746e9b/e2b6df0c-905c-453e-9d67-17ddc8e6c62c.png)

## 第二步

在模板选择器中，选择iOS平台，选择单视图应用程序模板，然后单击下一步。

![](https://docs-assets.developer.apple.com/published/0d19898b7e/06e80ff1-47f2-468e-a31b-1e7723241d25.png)

## 第三步

输入“Landmarks”作为产品名称，选中Use SwiftUI复选框，然后单击Next。选择一个路径来保存你的项目。

![](https://docs-assets.developer.apple.com/published/dadb5fcbd1/35b1c84d-126e-472c-9839-94b5c1cbca91.png)

## 第四步

在项目导航器中，单击以选择ContentView.swift。

默认情况下，SwiftUI视图文件声明两个结构。第一个结构实现了视图的必选协议，并描述了视图的内容和布局。第二个结构声明了该视图的预览。

> ContentView.swift

```swift
import SwiftUI

//
struct ContentView: View {
    var body: some View {
        Text("Hello World")
    }
}
//

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/e0c0b99dae/9b6f611b-14df-4592-a977-0784be8a7695.png)

## 第五步

在画布中，单击`Resume`以显示预览。

>Tips:如果画布不可见，请选择`Editor > Editor and Canvas`以显示它。

![](https://docs-assets.developer.apple.com/published/f29b7a9008/e43d6091-d28a-4437-9b1b-0bd5f7fdee38.png)

## 第六步

在`body`属性中，将“Hello World”更改为自己的问候语。

当您在视图的`body`属性中更改代码时，预览将更新以反映您的更改。

> ContentView.swift

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Hello SwiftUI!")
    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/98970c0a9b/e3341856-c7f8-4e9a-ba36-c6c714e64bc1.png)

# 第二节 自定义文本视图

您可以通过更改代码，或使用检查器查看可用的内容，并帮助您编写代码，来自定义视图的显示。

构建`Lanmarks`应用程序时，可以使用任意编辑器组合：源码编辑、画布或检查器。无论使用哪种工具，代码都会保持更新。

![](https://github.com/ly918/SwiftUI-Chinese-Documents/blob/master/Resource/customize-text-view.gif)

# 第三节 

# 第四节 

# 第五节 

# 第六节 



