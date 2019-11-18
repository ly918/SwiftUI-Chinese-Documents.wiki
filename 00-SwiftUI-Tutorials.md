# SwiftUI简介

SwiftUI是一种更为现代的编码方式，他可以为苹果任意平台声明用户界面。以更为快捷迅速的方式创建漂亮的动态应用程序！

![](https://docs-assets.developer.apple.com/published/14af8a1d55/56a30421-98c5-43e0-bffd-605086591b54.png)

## 只需描述你的布局

> 为视图的任何状态声明内容和布局。SwiftUI知道该状态何时更改，并更新视图，以匹配其呈现的状态。

```swift
List(landmarks) { landmark in
   HStack {
      Image(landmark.thumbnail)
      Text(landmark.name)
      Spacer()
      
      if landmark.isFavorite {
         Image(systemName: "star.fill")
            .foregroundColor(.yellow)
      }
   }
}
```

![](https://docs-assets.developer.apple.com/published/ce3a0b9890/c72f088f-5be9-46ad-9245-1cf8b4c735a0.png)

## 构建可重用组件

> 将小的、单一职责的视图组合成更大、更复杂的界面。在为苹果任意平台设计的应用程序之间共享您的自定义视图。

```swift
struct FeatureCard: View {
   var landmark: Landmark
   
   var body: some View {
      landmark.featureImage
         .resizable()
         .aspectRatio(3/2, contentMode: .fit)
         .overlay(TextOverlay(landmark))
   }
}
```

![](https://docs-assets.developer.apple.com/published/743b153005/81e4df2d-ac30-46b8-af30-32d0c8f6934e.png)

## 简化动画

> 创建平滑动画就像添加一个方法调用一样简单。SwiftUI会在需要时自动计算并设置过渡动画。

```swift
VStack {
   Badge()
      .frame(width: 300, height: 300)
      .animation(.easeInOut())
   Text(name)
      .font(.title)
      .animation(.easeInOut())
}
```

![](https://docs-assets.developer.apple.com/published/d5eb3eeeca/259ae6e6-f216-40d8-a0e6-a4b069bc473a.png)

## 在Xcode中实时预览

> 在不运行应用程序的情况下设计、生成和测试应用程序的界面。使用交互式预览测试控件和布局。

![](https://docs-assets.developer.apple.com/published/ad672c64ef/d2b6f136-fe76-4c69-95dd-d3b22c3d9836.png)

[下一节：01 创建并组合视图](https://github.com/ly918/SwiftUI-Chinese-Documents/wiki/01-Creating-And-Combining-Views)
