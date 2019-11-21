### 绘图和动画

# 视图动画和转场

使用SwiftUI时，无论效果在哪里，都可以对视图或视图状态的更改单独设置动画。SwiftUI负责处理这些组合、重叠和可中断动画的所有复杂性。

在本教程中，您将设置一个视图的动画，该视图包含一个图形，用于跟踪用户在使用Landmarks应用程序时的行为数据。使用`animation(_:)`修改器，您将看到设置视图动画是多么容易。

> 学习时间：25分钟
> 
> [下载地址：AnimatingViewsAndTransitions.zip](https://docs-assets.developer.apple.com/published/6178892d17/AnimatingViewsAndTransitions.zip)

# 第一节 向各个视图添加动画

在视图上使用`animation(_:)`修改器时，SwiftUI可以改变视图的任何`animatable(可动画)`属性。视图的颜色`color`、不透明度`opacity`、旋转`rotation`、大小`size`和其他属性都是可设置动画的。

![](https://docs-assets.developer.apple.com/published/33b40d8598/87e61b94-0b70-479c-af0b-b22f65f66d04.png)

## 步骤1

在`HikeView.swift`中，打开实时预览并尝试显示和隐藏图形。

请确保在本教程中使用实时预览，以便您可以尝试每个步骤的结果。

![](https://github.com/ly918/SwiftUI-Chinese-Documents/blob/master/Resource/_p22_explore-no-animations.gif)

## 步骤2

通过添加`animation(.easeInOut())`为按钮启用旋转动画。

> HikeView.swift

```swift
import SwiftUI

struct HikeView: View {
    var hike: Hike
    @State private var showDetail = false

    var body: some View {
        VStack {
            HStack {
                HikeGraph(data: hike.observations, path: \.elevation)
                    .frame(width: 50, height: 30)

                VStack(alignment: .leading) {
                    Text(hike.name)
                        .font(.headline)
                    Text(hike.distanceText)
                }

                Spacer()

                Button(action: {
                    self.showDetail.toggle()
                }) {
                    Image(systemName: "chevron.right.circle")
                        .imageScale(.large)
                        .rotationEffect(.degrees(showDetail ? 90 : 0))
                        .padding()
                        .animation(.easeInOut())
                }
            }

            if showDetail {
                HikeDetail(hike: hike)
            }
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/f48c084069/eeb33aef-2fd4-4191-89f9-798041f5ef20.png)

## 步骤3

当图形可见时，添加一个让按钮变大的动画。

`animation(_:)`修饰符将应用于其包装的视图中所有可动画的更改。

> HikeView.swift

```swift
import SwiftUI

struct HikeView: View {
    var hike: Hike
    @State private var showDetail = false

    var body: some View {
        VStack {
            HStack {
                HikeGraph(data: hike.observations, path: \.elevation)
                    .frame(width: 50, height: 30)

                VStack(alignment: .leading) {
                    Text(hike.name)
                        .font(.headline)
                    Text(hike.distanceText)
                }

                Spacer()

                Button(action: {
                    self.showDetail.toggle()
                }) {
                    Image(systemName: "chevron.right.circle")
                        .imageScale(.large)
                        .rotationEffect(.degrees(showDetail ? 90 : 0))
                        .scaleEffect(showDetail ? 1.5 : 1)
                        .padding()
                        .animation(.easeInOut())
                }
            }

            if showDetail {
                HikeDetail(hike: hike)
            }
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/f48c084069/eeb33aef-2fd4-4191-89f9-798041f5ef20.png)

## 步骤4

将动画类型从`easeInOut（）`更改为`spring（）`。

SwiftUI包括预定义或自定义宽松的基本动画，以及弹簧和流体动画。可以调整动画的速度、在动画开始之前设置延迟或指定动画重复。

> HikeView.swift

```swift
import SwiftUI

struct HikeView: View {
    var hike: Hike
    @State private var showDetail = false

    var body: some View {
        VStack {
            HStack {
                HikeGraph(data: hike.observations, path: \.elevation)
                    .frame(width: 50, height: 30)

                VStack(alignment: .leading) {
                    Text(hike.name)
                        .font(.headline)
                    Text(hike.distanceText)
                }

                Spacer()

                Button(action: {
                    self.showDetail.toggle()
                }) {
                    Image(systemName: "chevron.right.circle")
                        .imageScale(.large)
                        .rotationEffect(.degrees(showDetail ? 90 : 0))
                        .scaleEffect(showDetail ? 1.5 : 1)
                        .padding()
                        .animation(.spring())
                }
            }

            if showDetail {
                HikeDetail(hike: hike)
            }
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/f48c084069/eeb33aef-2fd4-4191-89f9-798041f5ef20.png)

## 步骤5

尝试通过在`scaleEffect`修改器的正上方添加另一个动画修改器来关闭旋转的动画。

**_实验_**

围绕SwiftUI尝试组合不同的动画效果，看看有什么不同的效果。

> HikeView.swift

```swift
import SwiftUI

struct HikeView: View {
    var hike: Hike
    @State private var showDetail = false

    var body: some View {
        VStack {
            HStack {
                HikeGraph(data: hike.observations, path: \.elevation)
                    .frame(width: 50, height: 30)

                VStack(alignment: .leading) {
                    Text(hike.name)
                        .font(.headline)
                    Text(hike.distanceText)
                }

                Spacer()

                Button(action: {
                    self.showDetail.toggle()
                }) {
                    Image(systemName: "chevron.right.circle")
                        .imageScale(.large)
                        .rotationEffect(.degrees(showDetail ? 90 : 0))
                        .animation(nil)
                        .scaleEffect(showDetail ? 1.5 : 1)
                        .padding()
                        .animation(.spring())
                }
            }

            if showDetail {
                HikeDetail(hike: hike)
            }
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/f48c084069/eeb33aef-2fd4-4191-89f9-798041f5ef20.png)

## 步骤6

在转到下一节之前，请删除两个动画（:）修改器。

> HikeView.swift

```swift
import SwiftUI

struct HikeView: View {
    var hike: Hike
    @State private var showDetail = false

    var body: some View {
        VStack {
            HStack {
                HikeGraph(data: hike.observations, path: \.elevation)
                    .frame(width: 50, height: 30)

                VStack(alignment: .leading) {
                    Text(hike.name)
                        .font(.headline)
                    Text(hike.distanceText)
                }

                Spacer()

                Button(action: {
                    self.showDetail.toggle()
                }) {
                    Image(systemName: "chevron.right.circle")
                        .imageScale(.large)
                        .rotationEffect(.degrees(showDetail ? 90 : 0))

                        .scaleEffect(showDetail ? 1.5 : 1)
                        .padding()

                }
            }

            if showDetail {
                HikeDetail(hike: hike)
            }
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/f48c084069/eeb33aef-2fd4-4191-89f9-798041f5ef20.png)