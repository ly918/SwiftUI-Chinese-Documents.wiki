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

## 步骤一 

打开Xcode并在Xcode的启动窗口中单击`Create a new Xcode`项目，或者选择`File>new>project`。

![](https://docs-assets.developer.apple.com/published/86b3746e9b/e2b6df0c-905c-453e-9d67-17ddc8e6c62c.png)

## 步骤二

在模板选择器中，选择iOS平台，选择单视图应用程序模板，然后单击下一步。

![](https://docs-assets.developer.apple.com/published/0d19898b7e/06e80ff1-47f2-468e-a31b-1e7723241d25.png)

## 步骤三

输入“Landmarks”作为产品名称，选中Use SwiftUI复选框，然后单击Next。选择一个路径来保存你的项目。

![](https://docs-assets.developer.apple.com/published/dadb5fcbd1/35b1c84d-126e-472c-9839-94b5c1cbca91.png)

## 步骤四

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

## 步骤五

在画布中，单击`Resume`以显示预览。

>Tips:如果画布不可见，请选择`Editor > Editor and Canvas`以显示它。

![](https://docs-assets.developer.apple.com/published/f29b7a9008/e43d6091-d28a-4437-9b1b-0bd5f7fdee38.png)

## 步骤六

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

> 接下来，您将使用检查器自定义文本视图。

## 步骤一

在预览中，按住`command`并单击问候语以打开结构化编辑弹出窗口，然后选择`Inspect`。

弹出窗口显示可自定义的不同属性，具体取决于所检查的视图类型。

![](https://docs-assets.developer.apple.com/published/aec530cea6/0ab89385-7f85-4a68-aeb1-091981441c41.png)

## 步骤二

使用检查器将文本更改为“Turtle Rock”，即您将在应用程序中显示的第一个地标的名称。

![](https://docs-assets.developer.apple.com/published/5120be04e5/c7f9a00c-8788-4a32-b06a-df7d3f9a793c.png)

## 步骤三

将`font`更改为`Title`。

这会将系统字体应用于该文本，以便它正确适应用户系统偏好的字体大小和设置。

![](https://docs-assets.developer.apple.com/published/fb4c1719fc/3dddc922-6ff8-45f2-873f-f4000b444393.png)

> 要自定义SwiftUI视图，可以调用名为`修饰符(modifier)`的方法。修饰符会包装视图以更改其显示或其他属性。每个修饰符都返回一个新视图，因此通常采用垂直的链式调用多个修饰符。

## 步骤四

手动编辑代码添加`foregroundColor（.green）`修饰符；这会将文本的颜色更改为绿色。

> ContentView.swift

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Turtle Rock")
            .font(.title)
            .foregroundColor(.green)
    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/8e5305741e/88f77724-fee8-4d71-81f8-473e0ad3abd5.png)

> 您的代码始终真实反应到视图上。因此当使用检查器更改或移除修饰符时，Xcode会立即更新视图以匹配代码。

## 步骤五

然后我们在代码编辑区，按住`command`并单击`Text`来打开检查器，然后从弹出窗口中选择`Inspect`。单击`Color`弹出菜单，然后选择`Inherited `, 将文本颜色再次更改为黑色。

![](https://docs-assets.developer.apple.com/published/b43fd9c517/f01b7910-c3b0-4f0e-8baa-626fb9837f5a.png)

## 步骤六

请注意，Xcode会自动更新代码以反映您的更改，并删除`foregroundColor（.green）`修饰符。

> ContentView.swift

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Turtle Rock")
            .font(.title)

    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```
![](https://docs-assets.developer.apple.com/published/feb3ff1ffd/e24d9005-3149-4f58-8429-9edc08956d36.png)

# 第三节 

## 使用堆栈组合视图

除了在上一节中创建的标题视图之外，还将添加文本视图，以包含有关地标的详细信息，例如公园的名称和所在的州。

创建SwiftUI视图时，可以在视图的`body`属性中描述其内容、布局和行为；但是，`body`属性只返回单个视图。您可以将多个视图组合并嵌入到`Stack`中，从而将视图水平、垂直或前后组合在一起。

在本节中，您将使用`VStack(垂直堆栈)`组合标题信息，使用`HStack(水平堆栈)`组合公园详情信息。

![](https://docs-assets.developer.apple.com/published/4a000d2c34/546a4d34-fef9-4574-a405-d16ec83ca7fe.png)

> 你可以使用Xcode的结构化编辑功能在容器视图中嵌入视图，也可以打开`Inspector `或使用`help`进行其他更多有用的更改。

## 步骤一

按住`command`并单击`Text`视图，会看到初始值设定项的显示结构化编辑弹出窗口，然后选择`Embed in VStack`。

![](https://docs-assets.developer.apple.com/published/3fe8196358/6c9430e2-d0b8-4aad-b113-4e12c698015a.png)

> 接下来，通过从`组件库`中拖动`Text`视图，将`Text`视图添加到`Stack`中。

通过单击Xcode窗口右上角的加号按钮（＋）打开`组件库`，然后将`Text`视图拖到`Turtle Rock`文本视图下面的位置。

![](https://docs-assets.developer.apple.com/published/0039b96d97/0bf5f692-6df1-4215-9049-f24fb398769e.png)

## 步骤三

将`Text`视图的默认文本替换为“Joshua Tree National Park”。

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Turtle Rock")
                .font(.title)
            Text("Joshua Tree National Park")
        }
    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/f9370783bb/002b2908-f82c-48f4-964b-839818f138db.png)

> 自定义位置文本的样式，以满足布局需求。

## 步骤四

将位置的`font`设置为`subheadline `。

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Turtle Rock")
                .font(.title)
            Text("Joshua Tree National Park")
                .font(.subheadline)
        }
    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/44b8b68910/f527f142-66df-481d-83df-8efd96f7ac2e.png)

## 步骤五

编辑`VStack`初始值设定项，以`leading`方式对齐视图。

默认情况下，`VStack`会将它们的内容按轴中心对齐，并提供上下文适当的间距。

```swift 
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack(alignment: .leading) {
            Text("Turtle Rock")
                .font(.title)
            Text("Joshua Tree National Park")
                .font(.subheadline)
        }
    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/41b845ae3e/67237ff7-0b42-4dff-8a66-6344d1412a55.png)

> 接下来，您将在位置文本的右侧添加另一个文本视图，该视图用于展示公园所在的州。

## 步骤六

在画布中，按住`command`并单击`Joshua Tree National Park`，然后选择`Embed In HStack`。

![](https://docs-assets.developer.apple.com/published/6b3ea9a885/65583827-425a-4943-ba5f-baf14cb7f84b.png)

## 步骤七

在地点文本后添加新的文本视图，将默认文本更改为公园所在的州，然后将其`font`设置为`subheadline `。

```swift
struct ContentView: View {
    var body: some View {
        VStack(alignment: .leading) {
            Text("Turtle Rock")
                .font(.title)
            HStack {
                Text("Joshua Tree National Park")
                    .font(.subheadline)
                Text("California")
                    .font(.subheadline)
            }
        }
    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/82bf171019/c296ef3c-325b-4af4-90ad-8b4e6f92fe10.png)

## 步骤八

> 若想使布局自动撑开并充满设备的宽，在`HStack`中添加`Spacer`来分隔`Joshua Tree National Park`和`California`两个文本视图。

`Spacer`将撑开`Stack`，以使其包含的视图充满其父视图的所有空间，而不是仅由其内容定义其大小。

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack(alignment: .leading) {
            Text("Turtle Rock")
                .font(.title)
            HStack {
                Text("Joshua Tree National Park")
                    .font(.subheadline)
                Spacer()
                Text("California")
                    .font(.subheadline)
            }
        }
    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/d710e469d5/d28ed82e-6b0c-478c-b19f-00ffd22be81e.png)

## 步骤九

最后，使用`padding()`修饰符方法给整个地标信息区域加一个边距。

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack(alignment: .leading) {
            Text("Turtle Rock")
                .font(.title)
            HStack {
                Text("Joshua Tree National Park")
                    .font(.subheadline)
                Spacer()
                Text("California")
                    .font(.subheadline)
            }
        }
        .padding()
    }
}

struct ContentView_Preview: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

![](https://docs-assets.developer.apple.com/published/ce9ecd1d48/def68a19-fb76-4a32-9e91-e9d2e93d4067.png)


# 第四节 

# 第五节 

# 第六节 



