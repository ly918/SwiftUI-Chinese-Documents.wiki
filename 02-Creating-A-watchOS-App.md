### 框架集成

# 创建watchOS应用程序

本教程为您提供了一个机会，让您可以应用您已经了解的有关SwiftUI的大部分内容，并且只需很少的努力将`Landmarks`应用程序迁移到`watchOS`。

在复制为iOS应用程序创建的共享数据和视图之前，您将首先向项目中添加`watchOS target`。所有资源就绪后，您将自定义SwiftUI视图，以便在`watchOS`上显示详情视图和列表视图。

> 学习时间：25分钟
> 
> [下载地址：CreatingAwatchOSApp.zip](https://docs-assets.developer.apple.com/published/2165a283e4/CreatingAwatchOSApp.zip)

# 第一节 添加watchOS Target

要创建watchOS应用程序，请首先将watchOS Target添加到项目中。Xcode将watchOS应用程序的文件夹和文件，以及构建和运行该应用程序所需的方案添加到项目中。

![](https://docs-assets.developer.apple.com/published/63210158da/e0da4add-62eb-477e-a3cb-14bffe3b83aa.png)

## 步骤1

选择`File > New > Target`。当工作模板表出现时，选择`watchOS`选项卡，选择`Watch App for iOS`应用程序模板，然后单击`Next`。

此模板将新的watchOS应用程序添加到您的项目中，并与iOS应用程序配对。

![](https://docs-assets.developer.apple.com/published/7c4c0e3171/d6813224-28f6-4018-8760-1cb6bb96b0b3.png)

## 步骤2

在表单中，输入`WatchLandmarks`作为产品名称。将语言设置为`Swift`，将用户界面设置为`SwiftUI`。选中`Include Notification Scene`复选框，然后单击“Finish”。

![](https://docs-assets.developer.apple.com/published/0e410cd923/da736411-4c52-4abf-ae51-9e6ddd226f93.png)

## 步骤3

> 如果Xcode提示，请单击“Activate”。

这将选择`WatchLandmarks`方案，以便您可以构建和运行watchOS应用程序。

![](https://docs-assets.developer.apple.com/published/634f53fe6b/51fc7f36-62da-4dab-8d54-c06d4e78c477.png)

## 步骤4

在`WatchLandmarks`扩展的“General”选项卡中，选中`Supports Running Without iOS App Installation(支持在不安装iOS应用程序的情况下运行)`复选框。

> 尽可能创建一个独立的watchOS应用程序。独立的watchOS应用不需要iOS配套应用。

![](https://docs-assets.developer.apple.com/published/b4945d0ae7/94f2aa28-3ceb-4928-a6cf-d56c8ba8a4da.png)

# 第二节 在目标之间共享文件

设置了watchOS目标后，需要共享iOS目标中的一些资源。您将重用`Landmark`应用程序的数据模型、一些资源文件以及两个平台都可以显示而无需修改的任何视图。

![](https://docs-assets.developer.apple.com/published/9e2e0a5ea5/fd7bc87f-a25e-4eab-887f-db6dbccb20e8.png)

## 步骤1

在项目导航器中，单击命令以选择以下文件：LandmarkRow.swift、Landmark.swift、UserData.swift、Data.swift、Profile.swift、Hike.swift和CircleImage.swift。

Landmark.swift、UserData.swift、Data.swift、Profile.swift和Hike.swift定义了应用程序的数据模型。您不会使用模型的所有方面，但需要所有文件才能成功编译应用程序。LandmarkRow.swift和CircleImage.swift都是应用程序可以在watchOS上显示的视图，无需任何更改。

![](https://docs-assets.developer.apple.com/published/2516e5613d/957216fe-af2b-49ec-ad0e-f9e71d6821be.png)

## 步骤2

在“文件检查器”中，选中“Target Membership”部分中的“WatchLandmarks Extension”复选框。

![](https://docs-assets.developer.apple.com/published/fe87456964/258a34ae-a565-43d4-a2a9-465f6e5b9999.png)

> 这使您在上一步中选择的文件可用于watchOS应用程序。

## 步骤3

在项目导航器中，选择Landmark组中的Assets.xclassets文件，并将其添加到`File`检查器的`Target Membership`部分中的`WatchLandmarks` Target中。

这与您在上一步中选择的`Target`不同。`WatchLandmarks Extension `Target包含你的应用程序的代码，而`WatchLandmarks Target`管理脚本、图标和相关资源。

![](https://docs-assets.developer.apple.com/published/42901f300e/fd3bf4ae-459b-468e-b611-eacb5a4358b2.png)

## 步骤4

在项目导航器中，选择`Resources`文件夹中的所有文件，然后在`File`检查器的`Target Membership`中将它们添加到`WatchLandmarks Extension `target中。

![](https://docs-assets.developer.apple.com/published/d6b7a62574/814b091f-1829-4f9a-9d9e-3ef17a08af56.png)

# 第三节 创建详情视图

现在iOS目标资源已经准备好用于watch应用程序，您需要创建一个watch的视图来显示地标详情。为了测试详情视图，您将为最大和最小的手表尺寸创建自定义预览，并对圆形视图进行一些更改，以便所有内容都适合手表界面。

![](https://docs-assets.developer.apple.com/published/98894c5bbd/c4e4de88-ba8e-49b9-9a6e-00ed9bc57f3b.png)

## 步骤1

在“项目导航器”中，单击WatchLandmarks扩展文件夹旁边的披露三角形以显示其内容，然后添加名为WatchLandmarkDetail的新SwiftUI视图。



步骤2



将userData、landmark和landmarkIndex属性添加到WatchLandmarkDetail结构中。



这些属性与您在处理用户输入时添加到LandmarkDetail结构中的属性相同。



在上一步中添加属性后，Xcode中将出现参数丢失错误。要修复错误，您需要执行以下两项操作之一：为属性提供默认值，或传递参数以设置视图的属性。



步骤3



在预览中，创建用户数据的实例，并使用它将landmark对象传递给WatchLandmarkView结构的初始值设定项。还需要将用户数据设置为视图的环境对象。



步骤4



在WatchLandmarkDetail.swift中，从body（）方法返回CircleImage视图。



在这里，您可以重用iOS项目中的CircleImage视图。因为您创建了一个可调整大小的图像，所以对.scaledToFill（）的调用将调整圆的大小，使其填充显示。



步骤5



为最大（44毫米）和最小（38毫米）的观察面创建预览。



通过对最大和最小的手表表面进行测试，你可以看到你的应用程序在屏幕上的缩放效果。一如既往，您应该在所有支持的设备大小上测试用户界面。



圆形图像将调整大小以填充显示的高度。不幸的是，这也限制了圆的宽度。要解决剪辑问题，您需要将图像嵌入VStack中，并进行一些额外的布局更改，以便圆形图像适合任何手表的宽度。



步骤6



将圆图像嵌入到VStack中。在图像下方显示地标名称及其信息。



如您所见，该信息不太适合在监视屏幕上显示，但您可以通过将VStack放在滚动视图中来解决这个问题。



步骤7



在滚动视图中包装垂直堆栈。



这会打开视图滚动，但会产生另一个问题：圆形图像现在会扩展到完全大小，并且会调整其他UI元素的大小以匹配图像大小。您需要调整圆图像的大小，以便屏幕上只显示圆和地标名称。



步骤8



将scaleToFill（）更改为scaleToFit（）。



这将缩放圆图像以匹配显示器的宽度。



步骤9



添加填充，使地标名称在圆图像下方可见。



步骤10



在“后退”按钮上添加标题。



这会将后退按钮的文本设置为“地标”。但是，在本教程后面添加“地标列表”视图之前，您不会看到“后退”按钮。