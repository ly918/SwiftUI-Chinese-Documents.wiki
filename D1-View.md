> protocol

# View

一个表示SwiftUI视图的类型。

[代码释义]()

## 声明

> protocol View

##  概述

通过声明遵守`View protocol`的类型来创建自定义视图。实现所需的`body`计算属性，以提供自定义视图的内容和行为。

## 主题

### 1 - Implementing a Custom View - 实现自定义视图

#### 1.1 视图的内容和行为。必需的，默认实现。
```swift
var body: Self.Body
```

> demo
```swift
struct ContentView: View {
    /// 1 - Implementing a Custom View - 实现自定义视图
    /// 视图的内容和行为。
    /// 必需的。默认实现。
    var body: some View {
        Text("Hello, World!")
            .background(Color.yellow)
            .border(Color.red, width: 2)
    }
}
```

### 2 - Sizing a Views - 制定视图的大小

#### 2.1 将视图定位在具有指定大小的不可见框架中
```swift
func frame(width: CGFloat?, height: CGFloat?, alignment: Alignment) -> View
```

#### 2.2 将视图定位在具有指定宽度和高度的不可见框架中。
```swift
func frame(minWidth: CGFloat?, idealWidth: CGFloat?, maxWidth: CGFloat?, minHeight: CGFloat?, idealHeight: CGFloat?, maxHeight: CGFloat?, alignment: Alignment) -> View
```

#### 2.3 将视图修复为理想大小。
```swift
func fixedSize() -> View
```

#### 2.4 将视图修复为理想大小，可指定垂直或水平方向的修复。
```swift
func fixedSize(horizontal: Bool, vertical: Bool) -> View
```

#### 2.5 设置父布局应将空间分配给子布局的优先级，默认为0。
```swift
func layoutPriority(Double) -> View
```

> demo
```swift
struct SizingInViews: View {
    /// 2 - Sizing a Views - 制定视图大小
    var body: some View {
        VStack {
            /// 2.1 将视图定位在具有指定大小的不可见框架中。
            Text("Hello, World!")
                .background(Color.yellow)
                .border(Color.red, width: 2)
                .frame(width: 200, height: 50, alignment: .topLeading)
            
            /// 2.2 将视图定位在具有指定宽度和高度的不可见框架中。
           Text("Hello, World 2Hello, World 2Hello, World 2Hello, World 2Hello, World 2Hello, World 2Hello")
                .background(Color.yellow)
                .border(Color.red, width: 2)
                .frame(minWidth: 10, idealWidth: 60, maxWidth: 300, minHeight: 10, idealHeight: 60, maxHeight: 300, alignment: .topTrailing)
            
            /// 2.3 将视图固定在其理想大小。
            Text("Hello, World3")
                .background(Color.yellow)
                .border(Color.red, width: 2)
                .fixedSize()
            
            /// 2.4 将视图修复为理想大小，可指定垂直或水平方向的修复。
            Text("Hello, World4Hello, World4HelloHello, World4Hello, World4HelloHello, World4Hello, World4HelloHello, World4Hello, World4HelloHello, World4Hello, World4Hello")
            .background(Color.yellow)
            .border(Color.red, width: 2)
            .fixedSize(horizontal: false, vertical: true)
            
            /// 2.5 指定布局优先级 默认为0
            Text("Hello, World5")
                .background(Color.yellow)
                .border(Color.red, width: 2)
                .layoutPriority(1)
            
        }
    }
}
```