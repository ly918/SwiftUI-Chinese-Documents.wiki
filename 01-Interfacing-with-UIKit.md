### 框架集成

# 与UIKit协作

SwiftUI与所有苹果平台上现有的UI框架无缝协作。例如，可以将UIKit视图和视图控制器放置在SwiftUI视图中，反之亦然。

本教程向您展示如何将主页的特色地标转换为包装UIPageViewController和UIPageControl实例。您将使用UIPageViewController来显示SwiftUI视图的轮播，并使用状态变量和绑定来协调整个用户界面中的数据更新。

> 学习时间：25分钟
> 
> [下载地址：InterfacingWithUIKit.zip](https://docs-assets.developer.apple.com/published/189399d05e/InterfacingWithUIKit.zip)

# 第一节

创建显示UIPageViewController的视图

要在SwiftUI中显示UIKit视图和视图控制器，可以创建遵守`UIViewRepresentable`和`UIViewControllerRepresentable`协议的类型，您的自定义类型创建并配置它们所表示的UIKit类型，而SwiftUI管理它们的生命周期，并在需要时更新它们。

![](https://docs-assets.developer.apple.com/published/06ea0e02e9/446b0347-5db8-4113-868c-6a4d2be8382e.png)

## 步骤1

创建一个名为`PageViewController.swift`的新SwiftUI视图文件，并声明`PageViewController`类型遵守`UIViewControllerRepresentable`。

页面视图控制器存储`UIViewController`实例的数组。这些是在地标之间滚动的页面。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]
}
```

> 接下来，添加`UIViewControllerRepresentable`协议的两个方法。

## 步骤2

添加`makeUIViewController（context:）`方法，该方法创建满足需求的`UIPageViewController`。

SwiftUI在准备好显示视图时调用此方法一次，然后管理视图控制器的生命周期。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)

        return pageViewController
    }
}
```

## 步骤3

添加一个`updateUIViewController（_:context:）`方法，该方法调用`setViewControllers(_:direction:animated:)`以显示数组中的第一个视图控制器。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)

        return pageViewController
    }

    func updateUIViewController(_ pageViewController: UIPageViewController, context: Context) {
        pageViewController.setViewControllers(
            [controllers[0]], direction: .forward, animated: true)
    }
}
```

> 创建另一个SwiftUI视图以显示UIViewControllerRepresentable视图。

## 步骤4

创建一个名为`PageView.swift`的新SwiftUI视图文件，并更新`PageView`类型以将`PageViewController`声明为子视图。

注意，泛型初始值设定项接受一个视图数组，并将每个视图嵌套在`UIHostingController`中。`UIHostingController`是`UIViewController`子类，表示UIKit上下文中的SwiftUI视图。

> PageView.swift

```swift
import SwiftUI

struct PageView<Page: View>: View {
    var viewControllers: [UIHostingController<Page>]

    init(_ views: [Page]) {
        self.viewControllers = views.map { UIHostingController(rootView: $0) }
    }

    var body: some View {
        PageViewController(controllers: viewControllers)
    }
}

struct PageView_Preview: PreviewProvider {
    static var previews: some View {
        PageView()
    }
}
```

## 步骤5

更新`PageView_Preview`以传递所需的视图数组，此时预览开始工作。

> PageView.swift

```swift
import SwiftUI

struct PageView<Page: View>: View {
    var viewControllers: [UIHostingController<Page>]

    init(_ views: [Page]) {
        self.viewControllers = views.map { UIHostingController(rootView: $0) }
    }

    var body: some View {
        PageViewController(controllers: viewControllers)
    }
}

struct PageView_Preview: PreviewProvider {
    static var previews: some View {
        PageView(features.map { FeatureCard(landmark: $0) })
            .aspectRatio(3/2, contentMode: .fit)
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤6

在继续下一步之前，将页面视图预览固定到画布，所有操作变化都会发生在此视图上。

![](https://docs-assets.developer.apple.com/published/85753d43f9/edd94b46-6e9c-4771-82ed-9e6e32f9b9ec.png)

# 第二节 创建视图控制器的数据源

在几个简单的步骤中，您已经完成了很多工作—`PageViewController`使用一个`UIPageViewController`在SwiftUI视图中显示内容。现在是时候让视图轮播滚动了。

![](https://docs-assets.developer.apple.com/published/4fbd667ef8/7dcf32c0-3b03-4b5f-8360-bdcc90fd3f23.png)

> 代表UIKit视图控制器的SwiftUI视图可以定义一个``类型，SwiftUI将其作为可表示视图上下文的一部分进行提供和管理。

## 步骤1

在`PageViewController`中声明嵌套的`Coordinator`类。

SwiftUI管理`UIViewControllerRepresentable`类型的`Coordinator`，并在调用上面创建的方法时将其作为上下文的一部分提供。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)

        return pageViewController
    }

    func updateUIViewController(_ pageViewController: UIPageViewController, context: Context) {
        pageViewController.setViewControllers(
            [controllers[0]], direction: .forward, animated: true)
    }

    class Coordinator: NSObject {
        var parent: PageViewController

        init(_ pageViewController: PageViewController) {
            self.parent = pageViewController
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤2

向`PageViewController`添加另一个方法以生成`Coordinator`。

SwiftUI在`makeUIViewController(context:)`之前调用此`makeCoordinator（）`方法，以便在配置视图控制器时可以访问`coordinator`对象。

> Tips 您可以使用这个`Coordinator`来实现常见的`Cocoa`模式，例如委托、数据源和通过`target-action`响应用户事件。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)

        return pageViewController
    }

    func updateUIViewController(_ pageViewController: UIPageViewController, context: Context) {
        pageViewController.setViewControllers(
            [controllers[0]], direction: .forward, animated: true)
    }

    class Coordinator: NSObject {
        var parent: PageViewController

        init(_ pageViewController: PageViewController) {
            self.parent = pageViewController
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤3

向`Coordinator`类型添加`UIPageViewControllerDataSource`一致性，并实现两个必需的方法。

这两个方法建立视图控制器之间的关系，以便您可以在它们之间来回滑动。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)

        return pageViewController
    }

    func updateUIViewController(_ pageViewController: UIPageViewController, context: Context) {
        pageViewController.setViewControllers(
            [controllers[0]], direction: .forward, animated: true)
    }

    class Coordinator: NSObject, UIPageViewControllerDataSource {
        var parent: PageViewController

        init(_ pageViewController: PageViewController) {
            self.parent = pageViewController
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerBefore viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index == 0 {
                return parent.controllers.last
            }
            return parent.controllers[index - 1]
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerAfter viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index + 1 == parent.controllers.count {
                return parent.controllers.first
            }
            return parent.controllers[index + 1]
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤4

将`coordinator`添加为`UIPageViewController`的数据源。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)
        pageViewController.dataSource = context.coordinator

        return pageViewController
    }

    func updateUIViewController(_ pageViewController: UIPageViewController, context: Context) {
        pageViewController.setViewControllers(
            [controllers[0]], direction: .forward, animated: true)
    }

    class Coordinator: NSObject, UIPageViewControllerDataSource {
        var parent: PageViewController

        init(_ pageViewController: PageViewController) {
            self.parent = pageViewController
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerBefore viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index == 0 {
                return parent.controllers.last
            }
            return parent.controllers[index - 1]
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerAfter viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index + 1 == parent.controllers.count {
                return parent.controllers.first
            }
            return parent.controllers[index + 1]
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤5

打开实时预览并测试滑动交互。

![](https://github.com/ly918/SwiftUI-Chinese-Documents/blob/master/Resource/_p42_swipe_interactions.gif)

# 第三节 在SwiftUI视图状态下跟踪页面

要准备添加自定义`UIPageControl`，需要一种方法从`PageView`中跟踪当前页。

为此，您将在`PageView`中声明`@State`属性，并将对该属性的绑定传递到`PageViewController`视图。`PageViewController`更新绑定以匹配当前可见页。

![](https://docs-assets.developer.apple.com/published/18e26aaede/b973968a-c007-40a3-a324-d1bc6871114b.png)

## 步骤1

首先添加一个`currentPage`绑定作为`PageViewController`的属性。

除了声明`@Binding`属性外，还要更新对`setViewControllers（u:direction:animated:）`的调用，传递`currentPage`绑定的值。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]
    @Binding var currentPage: Int

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)
        pageViewController.dataSource = context.coordinator

        return pageViewController
    }

    func updateUIViewController(_ pageViewController: UIPageViewController, context: Context) {
        pageViewController.setViewControllers(
            [controllers[currentPage]], direction: .forward, animated: true)
    }

    class Coordinator: NSObject, UIPageViewControllerDataSource {
        var parent: PageViewController

        init(_ pageViewController: PageViewController) {
            self.parent = pageViewController
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerBefore viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index == 0 {
                return parent.controllers.last
            }
            return parent.controllers[index - 1]
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerAfter viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index + 1 == parent.controllers.count {
                return parent.controllers.first
            }
            return parent.controllers[index + 1]
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤2

在`PageView`中声明`@State`变量，并在创建子`PageViewController`时向属性传递绑定。

**重要**

请记住使用`$`语法创建用状态来存储值的绑定。

> PageView.swift

```swift
import SwiftUI

struct PageView<Page: View>: View {
    var viewControllers: [UIHostingController<Page>]
    @State var currentPage = 0

    init(_ views: [Page]) {
        self.viewControllers = views.map { UIHostingController(rootView: $0) }
    }

    var body: some View {
        PageViewController(controllers: viewControllers, currentPage: $currentPage)
    }
}

struct PageView_Preview: PreviewProvider {
    static var previews: some View {
        PageView(features.map { FeatureCard(landmark: $0) })
            .aspectRatio(3/2, contentMode: .fit)
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤3

通过更改`PageViewController`的初始值，测试该值是否通过绑定流向`PageViewController`。

> PageView.swift

```swift
import SwiftUI

struct PageView<Page: View>: View {
    var viewControllers: [UIHostingController<Page>]
    @State var currentPage = 1

    init(_ views: [Page]) {
        self.viewControllers = views.map { UIHostingController(rootView: $0) }
    }

    var body: some View {
        PageViewController(controllers: viewControllers, currentPage: $currentPage)
    }
}

struct PageView_Preview: PreviewProvider {
    static var previews: some View {
        PageView(features.map { FeatureCard(landmark: $0) })
            .aspectRatio(3/2, contentMode: .fit)
    }
}
```

> _实验_：向`PageView`添加一个按钮，使`PageViewController`跳转到第二个视图。

> PageView.swift

```swift
import SwiftUI

struct PageView<Page: View>: View {
    var viewControllers: [UIHostingController<Page>]
    @State var currentPage = 1

    init(_ views: [Page]) {
        self.viewControllers = views.map { UIHostingController(rootView: $0) }
    }

    var body: some View {
        PageViewController(controllers: viewControllers, currentPage: $currentPage)
    }
}

struct PageView_Preview: PreviewProvider {
    static var previews: some View {
        PageView(features.map { FeatureCard(landmark: $0) })
            .aspectRatio(3/2, contentMode: .fit)
    }
}
```

![](https://docs-assets.developer.apple.com/published/74000de162/7c165c0c-2c01-4632-bc92-f45ef315f643.png)

## 步骤4

添加一个带有`currentPage`属性的文本视图，这样您就可以监视`@State`属性的值。

请注意，当您从一页刷到另一页时，值不会改变。

> PageView.swift

```swift
import SwiftUI

struct PageView<Page: View>: View {
    var viewControllers: [UIHostingController<Page>]
    @State var currentPage = 0

    init(_ views: [Page]) {
        self.viewControllers = views.map { UIHostingController(rootView: $0) }
    }

    var body: some View {
        VStack {
            PageViewController(controllers: viewControllers, currentPage: $currentPage)
            Text("Current Page: \(currentPage)")
        }
    }
}

struct PageView_Preview: PreviewProvider {
    static var previews: some View {
        PageView(features.map { FeatureCard(landmark: $0) })
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤5

> 在`PageViewController.swift`中，将协调器设置为`UIPageViewControllerDelegate`，并添加`pageViewController(_:didFinishAnimating:previousViewControllers:transitionCompleted completed: Bool) `方法。

由于SwiftUI在页面切换动画完成时调用此方法，因此可以找到当前视图控制器的索引并更新绑定。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]
    @Binding var currentPage: Int

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)
        pageViewController.dataSource = context.coordinator

        return pageViewController
    }

    func updateUIViewController(_ pageViewController: UIPageViewController, context: Context) {
        pageViewController.setViewControllers(
            [controllers[currentPage]], direction: .forward, animated: true)
    }

    class Coordinator: NSObject, UIPageViewControllerDataSource, UIPageViewControllerDelegate {
        var parent: PageViewController

        init(_ pageViewController: PageViewController) {
            self.parent = pageViewController
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerBefore viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index == 0 {
                return parent.controllers.last
            }
            return parent.controllers[index - 1]
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerAfter viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index + 1 == parent.controllers.count {
                return parent.controllers.first
            }
            return parent.controllers[index + 1]
        }

        func pageViewController(_ pageViewController: UIPageViewController, didFinishAnimating finished: Bool, previousViewControllers: [UIViewController], transitionCompleted completed: Bool) {
            if completed,
                let visibleViewController = pageViewController.viewControllers?.first,
                let index = parent.controllers.firstIndex(of: visibleViewController)
            {
                parent.currentPage = index
            }
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

## 步骤6

除了`dataSource`之外，还将`coordinator`指定为`UIPageViewController`的委托。

当在两个方向上连接绑定后，文本视图会在每次刷新后更新以显示正确的页码。

> PageViewController.swift

```swift
import SwiftUI
import UIKit

struct PageViewController: UIViewControllerRepresentable {
    var controllers: [UIViewController]
    @Binding var currentPage: Int

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    func makeUIViewController(context: Context) -> UIPageViewController {
        let pageViewController = UIPageViewController(
            transitionStyle: .scroll,
            navigationOrientation: .horizontal)
        pageViewController.dataSource = context.coordinator
        pageViewController.delegate = context.coordinator

        return pageViewController
    }

    func updateUIViewController(_ pageViewController: UIPageViewController, context: Context) {
        pageViewController.setViewControllers(
            [controllers[currentPage]], direction: .forward, animated: true)
    }

    class Coordinator: NSObject, UIPageViewControllerDataSource, UIPageViewControllerDelegate {
        var parent: PageViewController

        init(_ pageViewController: PageViewController) {
            self.parent = pageViewController
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerBefore viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index == 0 {
                return parent.controllers.last
            }
            return parent.controllers[index - 1]
        }

        func pageViewController(
            _ pageViewController: UIPageViewController,
            viewControllerAfter viewController: UIViewController) -> UIViewController?
        {
            guard let index = parent.controllers.firstIndex(of: viewController) else {
                return nil
            }
            if index + 1 == parent.controllers.count {
                return parent.controllers.first
            }
            return parent.controllers[index + 1]
        }

        func pageViewController(_ pageViewController: UIPageViewController, didFinishAnimating finished: Bool, previousViewControllers: [UIViewController], transitionCompleted completed: Bool) {
            if completed,
                let visibleViewController = pageViewController.viewControllers?.first,
                let index = parent.controllers.firstIndex(of: visibleViewController)
            {
                parent.currentPage = index
            }
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/3d2960d591/d22ede9f-1a6b-4dd7-b89e-0b67c9741bc3.png)

# 第四节 添加自定义分页控件

您已经准备好向视图中添加自定义`UIPageControl`，该控件包装在`SwiftUI`的`UIViewRepresentable`视图中。

![](https://docs-assets.developer.apple.com/published/f629014f7d/da5206ba-817d-4a66-b58b-8a64804f82a4.png)

## 步骤1

创建一个新的SwiftUI视图文件，名为`PageControl.swift`。更新`PageControl`类型以遵守`UIViewRepresentable`协议。

`UIViewRepresentable`和`UIViewControllerRepresentable`类型具有相同的生命周期，其方法与其基础的UIKit类型相对应。

> PageControl.swift

```swift
import SwiftUI
import UIKit

struct PageControl: UIViewRepresentable {
    var numberOfPages: Int
    @Binding var currentPage: Int

    func makeUIView(context: Context) -> UIPageControl {
        let control = UIPageControl()
        control.numberOfPages = numberOfPages

        return control
    }

    func updateUIView(_ uiView: UIPageControl, context: Context) {
        uiView.currentPage = currentPage
    }
}
```

![](https://docs-assets.developer.apple.com/published/c29cafb82e/08f6ec19-95e2-4fb7-b75e-adb470df6249.png)

## 步骤2

将文本框替换为`PageControl`，从`VStack`切换到`ZStack`进行布局。

因为我们正在讲页数和绑定传递到当前页，所以`PageControl`已显示正确的值。

> PageView.swift

```swift
import SwiftUI

struct PageView<Page: View>: View {
    var viewControllers: [UIHostingController<Page>]
    @State var currentPage = 0

    init(_ views: [Page]) {
        self.viewControllers = views.map { UIHostingController(rootView: $0) }
    }

    var body: some View {
        ZStack(alignment: .bottomTrailing) {
            PageViewController(controllers: viewControllers, currentPage: $currentPage)
            PageControl(numberOfPages: viewControllers.count, currentPage: $currentPage)
                .padding(.trailing)
        }
    }
}

struct PageView_Preview: PreviewProvider {
    static var previews: some View {
        PageView(features.map { FeatureCard(landmark: $0) })
    }
}
```

> 下一步，让`PageControl`交互，这样用户可以点击一边或另一边时，页面可以随之滚动。

## 步骤3

在`PageControl`中创建嵌套的`Coordinator`类型，并添加`makeCoordinator（）`方法以创建并返回新的协调器。

由于`UIPageControl`是`UIControl`子类，故使用`target-action`模式而不是代理，所以此`Coordinator`实现`@objc`方法来更新` current page`的绑定。

> PageControl.swift

```swift
import SwiftUI
import UIKit

struct PageControl: UIViewRepresentable {
    var numberOfPages: Int
    @Binding var currentPage: Int

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    func makeUIView(context: Context) -> UIPageControl {
        let control = UIPageControl()
        control.numberOfPages = numberOfPages

        return control
    }

    func updateUIView(_ uiView: UIPageControl, context: Context) {
        uiView.currentPage = currentPage
    }

    class Coordinator: NSObject {
        var control: PageControl

        init(_ control: PageControl) {
            self.control = control
        }

        @objc func updateCurrentPage(sender: UIPageControl) {
            control.currentPage = sender.currentPage
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/b05b2d5588/30ab3285-1c61-49a6-913a-5782c003a714.png)

## 步骤4

将`Coordinator`添加为`valueChanged`事件的目标，指定`updateCurrentPage（sender:）`方法作为要执行的操作。

> PageControl.swift

```swift
import SwiftUI
import UIKit

struct PageControl: UIViewRepresentable {
    var numberOfPages: Int
    @Binding var currentPage: Int

    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }

    func makeUIView(context: Context) -> UIPageControl {
        let control = UIPageControl()
        control.numberOfPages = numberOfPages
        control.addTarget(
            context.coordinator,
            action: #selector(Coordinator.updateCurrentPage(sender:)),
            for: .valueChanged)

        return control
    }

    func updateUIView(_ uiView: UIPageControl, context: Context) {
        uiView.currentPage = currentPage
    }

    class Coordinator: NSObject {
        var control: PageControl

        init(_ control: PageControl) {
            self.control = control
        }

        @objc func updateCurrentPage(sender: UIPageControl) {
            control.currentPage = sender.currentPage
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/b05b2d5588/30ab3285-1c61-49a6-913a-5782c003a714.png)

## 步骤5

现在尝试所有不同的交互，`PageView`展示了UIKit和SwiftUI视图以及控制器是如何协同工作的。

![](https://github.com/ly918/SwiftUI-Chinese-Documents/blob/master/Resource/_p42_all_interactions.gif)
