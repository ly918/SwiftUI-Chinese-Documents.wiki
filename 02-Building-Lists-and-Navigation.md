# 构建列表和导航

设置了基本地标详情视图后，需要为用户提供查看地标所有列表和查看每个地标详情的方法。

您将创建显示所有地标信息的视图，并动态生成一个滚动列表，用户可以点击该列表查看地标的详情视图。要微调UI，您将使用Xcode的画布以不同的设备大小呈现多个预览。

下载项目文件以开始构建此项目，并执行以下步骤。

> 学习时间：35分钟
>
> [下载示例：BuildingListsAndNavigation.zip](https://docs-assets.developer.apple.com/published/58bd04ddca/BuildingListsAndNavigation.zip)

# 第一节 了解示例数据。

在第一个教程中，我们将数据硬编码到所有自定义视图中。在这里，您将学习如何将数据传递到自定义视图中以动态显示。

首先[下载示例项目](https://docs-assets.developer.apple.com/published/58bd04ddca/BuildingListsAndNavigation.zip)并熟悉示例数据。

![](https://docs-assets.developer.apple.com/published/4d4a25cd2c/2f8f9d15-348e-4c7f-b53d-be31a5d8c457.png)

## 步骤1

在项目导航器中，选择`Models>Landmark.swift`。

`Landmark.swift`声明了一个Landmark结构，该结构存储应用程序需要显示的所有`Landmark`信息，并从`landmarkData.json`导入一组`Landmark`数据。

> Landmark.swift

```swift
import SwiftUI
import CoreLocation

struct Landmark: Hashable, Codable {
    var id: Int
    var name: String
    fileprivate var imageName: String
    fileprivate var coordinates: Coordinates
    var state: String
    var park: String
    var category: Category

    var locationCoordinate: CLLocationCoordinate2D {
        CLLocationCoordinate2D(
            latitude: coordinates.latitude,
            longitude: coordinates.longitude)
    }

    enum Category: String, CaseIterable, Codable, Hashable {
        case featured = "Featured"
        case lakes = "Lakes"
        case rivers = "Rivers"
    }
}

extension Landmark {
    var image: Image {
        ImageStore.shared.image(name: imageName)
    }
}

struct Coordinates: Hashable, Codable {
    var latitude: Double
    var longitude: Double
}
```

## 步骤2

在项目导航器中，选择`Resources>landmarkData.json`。

您将在本教程的其余部分以及随后的所有内容中使用此示例数据。

> landmarkData.json

```
[
    {
        "name": "Turtle Rock",
        "category": "Featured",
        "city": "Twentynine Palms",
        "state": "California",
        "id": 1001,
        "park": "Joshua Tree National Park",
        "coordinates": {
            "longitude": -116.166868,
            "latitude": 34.011286
        },
        "imageName": "turtlerock"
    },
    {
        "name": "Silver Salmon Creek",
        "category": "Lakes",
        "city": "Port Alsworth",
        "state": "Alaska",
        "id": 1002,
        "park": "Lake Clark National Park and Preserve",
        "coordinates": {
            "longitude": -152.665167,
            "latitude": 59.980167
        },
        "imageName": "silversalmoncreek"
    },
    ...
]
```

## 步骤3

请注意，我们将`ContentView`类型重命名为`LandmarkDetail`。

在本教程和以下每个教程中，您将创建多个视图类型。

> LandmarkDetail.swift

```swift
import SwiftUI

struct LandmarkDetail: View {
    var body: some View {
        VStack {
            MapView()
                .frame(height: 300)

            CircleImage()
                .offset(y: -130)
                .padding(.bottom, -130)

            VStack(alignment: .leading) {
                Text("Turtle Rock")
                    .font(.title)

                HStack(alignment: .top) {
                    Text("Joshua Tree National Park")
                        .font(.subheadline)
                    Spacer()
                    Text("California")
                        .font(.subheadline)
                }
            }
            .padding()

            Spacer()
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/3b15d468d6/66500a4f-0179-44e6-acb0-af94689d9e8e.png)

# 第二节 创建行视图

本节中构建的第一个视图是行视图，用于显示每个地标的详细信息。此行视图声明了一个属性即`landmark `，其用于存储地标信息，以便行视图可以显示任何地标。稍后，您将把多个行视图合并成一个地标列表。

![](https://docs-assets.developer.apple.com/published/85533d27ef/6f1c3da5-34c7-4c27-ba77-270ed2a29272.png)

## 步骤1

创建一个新的SwiftUI视图，名为`LandmarkRow.swift`。

![](https://docs-assets.developer.apple.com/published/9ad2351b7a/0a6c0232-6d61-4e8b-9e04-27cfda47bf2b.png)

## 步骤2

如果预览尚未显示，请通过选择`Editor > Editor and Canvas`，来显示画布，然后单击“Resume”。

![](https://docs-assets.developer.apple.com/published/c7ae8b0617/ac99f015-33b0-4d83-bca2-ab843896b92f.png)

## 步骤3

添加`landmark`作为`LandmarkRow`的存储属性。

添加`landmark`属性时，预览将停止工作，因为`LandmarkRow`类型在初始化期间需要`landmark`实例。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        Text("Hello World")
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkRow()
    }
}
```

> 想要修复预览，需要修改`PreviewProvider`。

## 步骤4

在`LandmarkRow_Previews`的`static previews`属性中，将`landmarkData`数组的第一个元素作为`LandmarkRow`参数添加到LandmarkRow初始值设定项中。

预览可以正常显示文本`Hello World`了。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        Text("Hello World")
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkRow(landmark: landmarkData[0])
    }
}
```

![](https://docs-assets.developer.apple.com/published/1e42b3223a/292b74a6-0174-4773-b84b-b8a67d5f91d3.png)

> 修复后，可以为行视图生成布局。

## 步骤5

将文本视图嵌入到`HStack`中。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        HStack {
            Text("Hello World")
        }
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkRow(landmark: landmarkData[0])
    }
}
```

![](https://docs-assets.developer.apple.com/published/1e42b3223a/292b74a6-0174-4773-b84b-b8a67d5f91d3.png)

## 步骤6

修改文本视图以使用`landmark`的`name`属性。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        HStack {
            Text(landmark.name)
        }
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkRow(landmark: landmarkData[0])
    }
}
```

![](https://docs-assets.developer.apple.com/published/984fe84c46/1af0ba10-39d6-4513-9d08-3bac23bacfdd.png)

## 步骤7

在`Text`视图之前添加`Image`视图来完成行视图。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        HStack {
            landmark.image
                .resizable()
                .frame(width: 50, height: 50)
            Text(landmark.name)
        }
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkRow(landmark: landmarkData[0])
    }
}
```

![](https://docs-assets.developer.apple.com/published/bf533dba8c/e9b0dda6-d1f3-448c-bd54-2f1df19f3f90.png)

# 第三节 自定义行预览

Xcode的画布自动识别并显示当前编辑器中遵守`PreviewProvider`协议的任何类型。`PreviewProvider`返回一个或多个视图，并提供配置大小和设备的选项。

您可以自定义`PreviewProvider`返回的内容，以准确呈现对您最有帮助的预览。

![](https://docs-assets.developer.apple.com/published/896c80574d/de4301fa-bf9c-45ac-b7f2-bbb990ccb41b.png)

## 步骤1 

在`LandmarkRow_Previews`中，将`landmark`参数更新为`landmarkData`数组中的第二个元素。

预览立即显示第二个示例地标，而不是第一个。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        HStack {
            landmark.image
                .resizable()
                .frame(width: 50, height: 50)
            Text(landmark.name)
        }
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkRow(landmark: landmarkData[1])
    }
}
```

![](https://docs-assets.developer.apple.com/published/bf533dba8c/e9b0dda6-d1f3-448c-bd54-2f1df19f3f90.png)

## 步骤2

使用`previewLayout(_:) `设置一个与列表中的行近似的大小。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        HStack {
            landmark.image
                .resizable()
                .frame(width: 50, height: 50)
            Text(landmark.name)
        }
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkRow(landmark: landmarkData[1])
            .previewLayout(.fixed(width: 300, height: 70))
    }
}
```

![](https://docs-assets.developer.apple.com/published/b7c4de7d0e/d3cdd53a-c3c5-4154-84fc-cbb6a3137aef.png)

> 可以使用`Group`从`PreviewProvider`返回多个视图预览。

## 步骤3

将返回的行包装在一个`Group`中，然后再次添加第一行。

`Group`是用于对视图内容进行分组的容器。Xcode将组的子视图呈现为画布中的单独预览。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        HStack {
            landmark.image
                .resizable()
                .frame(width: 50, height: 50)
            Text(landmark.name)
        }
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        Group {
            LandmarkRow(landmark: landmarkData[0])
                .previewLayout(.fixed(width: 300, height: 70))
            LandmarkRow(landmark: landmarkData[1])
                .previewLayout(.fixed(width: 300, height: 70))
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/75f9d3f9d0/c90b0788-22e2-4a25-9a7f-4daaccd9e7b4.png)

## 步骤4

要简化代码，请将`previewLayout（:）`调用移到`Group`的外部。

视图的子级视图继承视图的上下文设置，如预览配置。

> LandmarkRow.swift

```swift
import SwiftUI

struct LandmarkRow: View {
    var landmark: Landmark

    var body: some View {
        HStack {
            landmark.image
                .resizable()
                .frame(width: 50, height: 50)
            Text(landmark.name)
        }
    }
}

struct LandmarkRow_Previews: PreviewProvider {
    static var previews: some View {
        Group {
            LandmarkRow(landmark: landmarkData[0])
            LandmarkRow(landmark: landmarkData[1])
        }
        .previewLayout(.fixed(width: 300, height: 70))
    }
}
```

![](https://docs-assets.developer.apple.com/published/75f9d3f9d0/c90b0788-22e2-4a25-9a7f-4daaccd9e7b4.png)

> Tips：在`PreviewProvider`中编写的代码只会改变Xcode在画布中显示的内容。

# 第四节 创建地标列表

使用SwiftUI的`List`类型时，可以显示特定于平台的视图列表。列表的元素可以是静态的，比如您目前创建的堆栈的子视图，也可以是动态生成的。您甚至可以混合静态和动态生成的视图。

![](https://docs-assets.developer.apple.com/published/44166ac7c3/c91b6546-1230-43a2-8867-2f0e445edb99.png)

## 步骤1

创建一个新的`SwiftUI View`，名为`LandmarkList.swift`。

![](https://docs-assets.developer.apple.com/published/991c52db4e/afb6dc59-cdb8-4b64-9bce-30f87cbbeec4.png)

## 步骤2

将默认`Text`视图替换为`List`，并提供前两个`Landmark`作为列表子级的`LandmarkRow`实例。

预览显示了两个地标，它们以适合iOS的列表样式呈现。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        List {
            LandmarkRow(landmark: landmarkData[0])
            LandmarkRow(landmark: landmarkData[1])
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
    }
}
```

![](https://docs-assets.developer.apple.com/published/015d0893e0/c7331868-db52-4fda-a65b-117c32e848d9.png)

# 第五节 动态化列表

您可以直接从集合中生成行，而不是单独的指定列表中的元素。

通过传递数据集合并为集合中的每个元素提供视图的闭包，可以创建显示集合元素的列表。列表使用提供的闭包将集合中的每个元素转换为子视图。

![](https://docs-assets.developer.apple.com/published/68bcad7759/3f2f8071-97e1-481e-92a2-efb18be01ec7.png)

## 步骤1

删除两个静态`LandmarkRow`，并将`landmarkData `传递给`Lisst`初始值设定项。

`List`使用`identifiable`数据。您可以通过以下两种方式之一生产`identifiable`数据：1、使用`key path`属性标识每个元素；2、使数据遵守`Identifiable`协议。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        List(landmarkData, id: \.id) { landmark in

        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
    }
}
```

## 步骤2

通过从闭包返回`LandmarkRow`来动态生成列表。

这将为`landmarkData`数组中的每个元素创建一个`LandmarkRow`。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        List(landmarkData, id: \.id) { landmark in
            LandmarkRow(landmark: landmark)
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
    }
}
```

![](https://docs-assets.developer.apple.com/published/d47dc2b795/ae394022-c710-4c86-9226-7e0ca225c287.png)

> 接下来，您将通过使`Landmark`遵守`Identifiable`来简化代码。

## 步骤3

切换到`Landmark.swift`并声明`Identifiable`协议。

由于`Landmark`类型已经具有`Identifiable`所需的id属性，因此没有其他工作要做。

> Landmark.swift

```swift
import SwiftUI
import CoreLocation

struct Landmark: Hashable, Codable, Identifiable {
    var id: Int
    var name: String
    fileprivate var imageName: String
    fileprivate var coordinates: Coordinates
    var state: String
    var park: String
    var category: Category

    var locationCoordinate: CLLocationCoordinate2D {
        CLLocationCoordinate2D(
            latitude: coordinates.latitude,
            longitude: coordinates.longitude)
    }

    enum Category: String, CaseIterable, Codable, Hashable {
        case featured = "Featured"
        case lakes = "Lakes"
        case rivers = "Rivers"
    }
}

extension Landmark {
    var image: Image {
        ImageStore.shared.image(name: imageName)
    }
}

struct Coordinates: Hashable, Codable {
    var latitude: Double
    var longitude: Double
}
```

![](https://docs-assets.developer.apple.com/published/d47dc2b795/ae394022-c710-4c86-9226-7e0ca225c287.png)

# 步骤4

切换回`LandmarkList.swift`并删除id参数。

从现在起，您将能够直接使用`Landmark`的集合。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        List(landmarkData) { landmark in
            LandmarkRow(landmark: landmark)
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
    }
}
```

![](https://docs-assets.developer.apple.com/published/d47dc2b795/ae394022-c710-4c86-9226-7e0ca225c287.png)

# 第六节 在列表和详情之间设置导航

列表呈现正确，但您还不能轻触每个`LandmarkRow`来查看该地标的详情页面。

通过把`List`嵌入到`NavigationView`中使其具有导航功能，然后在`NavigationLink`中嵌入每一行`LandmarkRow`，并设置要跳转的目标视图。

![](https://docs-assets.developer.apple.com/published/48fe9ab0a3/c6f21df9-1d6d-42d4-b21b-0a2588f4cd97.png)

## 步骤1

在`NavigationView`中嵌入动态生成的`LandmarkList`。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        NavigationView {
            List(landmarkData) { landmark in
                LandmarkRow(landmark: landmark)
            }
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
    }
}
```

![](https://docs-assets.developer.apple.com/published/078a12e536/fcb13cb6-a8e3-4c95-a2fd-a84499a1fa2b.png)

## 步骤2

在显示列表时，调用`navigationBarTitle（:）`修饰符方法设置导航栏的标题。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        NavigationView {
            List(landmarkData) { landmark in
                LandmarkRow(landmark: landmark)
            }
            .navigationBarTitle(Text("Landmarks"))
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
    }
}
```

![](https://docs-assets.developer.apple.com/published/5b8ab68b99/68c34606-0d41-43a9-b23a-bbffe91177d8.png)

## 步骤3

在`List`的闭包中，将返回的`Row`包装在`NavigationLink `中，指定`LandmarkDetail`视图作为跳转目标。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        NavigationView {
            List(landmarkData) { landmark in
                NavigationLink(destination: LandmarkDetail()) {
                    LandmarkRow(landmark: landmark)
                }
            }
            .navigationBarTitle(Text("Landmarks"))
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
    }
}
```

![](https://docs-assets.developer.apple.com/published/cc6a7ca326/8836c67a-db03-40d6-a84a-3d3809940f81.png)

## 步骤4

通过切换到实时预览模式，您可以在预览中直接尝试导航功能。单击`Live Preview`按钮并点击地标行访问详情页。

![](https://docs-assets.developer.apple.com/published/5e3976774d/d90e14ef-fcfe-4ef4-9bf8-d050bc9a42a4.png)

# 第7节 将数据传递到子视图

`LandmarkDetail`视图仍然使用硬编码方式来显示地标。与`LandmarkRow`一样，`LandmarkDetail`类型及其包含的视图需要使用`landmark`属性作为其数据源。

从子视图开始，您将转换`CircleImage`、`MapView`和`LandmarkDetail`以显示传入的数据，而不是对每行进行硬编码。

![](https://docs-assets.developer.apple.com/published/c3380010bf/cb49732f-cb3e-4e77-a2e6-84f7f7618502.png)

## 步骤1

在`CircleImage.swift`中，将存储属性`image`添加到`CircleImage`。

这是使用SwiftUI构建视图时的常见模式。您的自定义视图通常会包装一系列修饰符。

> CircleImage.swift

```swift
import SwiftUI

struct CircleImage: View {
    var image: Image

    var body: some View {
        image
            .clipShape(Circle())
            .overlay(Circle().stroke(Color.white, lineWidth: 4))
            .shadow(radius: 10)
    }
}

struct CircleImage_Preview: PreviewProvider {
    static var previews: some View {
        CircleImage()
    }
}
```

## 步骤2

更新`CircleImage_Preview `以传递名为`Turtle Rock`的`Image`。

> CircleImage.swift

```swift
import SwiftUI

struct CircleImage: View {
    var image: Image

    var body: some View {
        image
            .clipShape(Circle())
            .overlay(Circle().stroke(Color.white, lineWidth: 4))
            .shadow(radius: 10)
    }
}

struct CircleImage_Preview: PreviewProvider {
    static var previews: some View {
        CircleImage(image: Image("turtlerock"))
    }
}
```

步骤3

在`MapView.swift`中，向`MapView`添加一个`coordinate`属性，并将代码转换为使用该属性，而不是硬编码纬度和经度。

> MapView.swift

```swift
import SwiftUI
import MapKit

struct MapView: UIViewRepresentable {
    var coordinate: CLLocationCoordinate2D

    func makeUIView(context: Context) -> MKMapView {
        MKMapView(frame: .zero)
    }

    func updateUIView(_ view: MKMapView, context: Context) {

        let span = MKCoordinateSpan(latitudeDelta: 0.02, longitudeDelta: 0.02)
        let region = MKCoordinateRegion(center: coordinate, span: span)
        view.setRegion(region, animated: true)
    }
}

struct MapView_Preview: PreviewProvider {
    static var previews: some View {
        MapView()
    }
}
```

## 步骤4

更新`MapView_Preview`以传递数据数组中第一个地标元素的坐标。

> MapView.swift

```swift
import SwiftUI
import MapKit

struct MapView: UIViewRepresentable {
    var coordinate: CLLocationCoordinate2D

    func makeUIView(context: Context) -> MKMapView {
        MKMapView(frame: .zero)
    }

    func updateUIView(_ view: MKMapView, context: Context) {
        let span = MKCoordinateSpan(latitudeDelta: 0.02, longitudeDelta: 0.02)
        let region = MKCoordinateRegion(center: coordinate, span: span)
        view.setRegion(region, animated: true)
    }
}

struct MapView_Preview: PreviewProvider {
    static var previews: some View {
        MapView(coordinate: landmarkData[0].locationCoordinate)
    }
}
```

## 步骤5

在`LandmarkDetail.swift`中，将`Landmark`属性添加到`LandmarkDetail`类中。

> LandmarkDetail.swift

```swift
import SwiftUI

struct LandmarkDetail: View {
    var landmark: Landmark

    var body: some View {
        VStack {
            MapView()
                .frame(height: 300)

            CircleImage()
                .offset(y: -130)
                .padding(.bottom, -130)

            VStack(alignment: .leading) {
                Text("Turtle Rock")
                    .font(.title)

                HStack(alignment: .top) {
                    Text("Joshua Tree National Park")
                        .font(.subheadline)
                    Spacer()
                    Text("California")
                        .font(.subheadline)
                }
            }
            .padding()

            Spacer()
        }
    }
}

struct LandmarkDetail_Preview: PreviewProvider {
    static var previews: some View {
        LandmarkDetail()
    }
}
```

步骤6

更新`LandmarkDetail_Preview`以使用`landmarkData`数组中的第一个地标元素。

> LandmarkDetail.swift

```swift
import SwiftUI

struct LandmarkDetail: View {
    var landmark: Landmark

    var body: some View {
        VStack {
            MapView()
                .frame(height: 300)

            CircleImage()
                .offset(y: -130)
                .padding(.bottom, -130)

            VStack(alignment: .leading) {
                Text("Turtle Rock")
                    .font(.title)

                HStack(alignment: .top) {
                    Text("Joshua Tree National Park")
                        .font(.subheadline)
                    Spacer()
                    Text("California")
                        .font(.subheadline)
                }
            }
            .padding()

            Spacer()
        }
    }
}

struct LandmarkDetail_Preview: PreviewProvider {
    static var previews: some View {
        LandmarkDetail(landmark: landmarkData[0])
    }
}
```

## 步骤7

将所需的数据下传给自定义类型。

> LandmarkDetail.swift

```swift
import SwiftUI

struct LandmarkDetail: View {
    var landmark: Landmark

    var body: some View {
        VStack {
            MapView(coordinate: landmark.locationCoordinate)
                .frame(height: 300)

            CircleImage(image: landmark.image)
                .offset(y: -130)
                .padding(.bottom, -130)

            VStack(alignment: .leading) {
                Text(landmark.name)
                    .font(.title)

                HStack(alignment: .top) {
                    Text(landmark.park)
                        .font(.subheadline)
                    Spacer()
                    Text(landmark.state)
                        .font(.subheadline)
                }
            }
            .padding()

            Spacer()
        }
    }
}

struct LandmarkDetail_Preview: PreviewProvider {
    static var previews: some View {
        LandmarkDetail(landmark: landmarkData[0])
    }
}
```

## 步骤8

最后，调用`navigationBarTitle(_:displayMode:)`修饰符，在显示详情视图时为导航栏提供标题。

> LandmarkDetail.swift

```swift
import SwiftUI

struct LandmarkDetail: View {
    var landmark: Landmark

    var body: some View {
        VStack {
            MapView(coordinate: landmark.locationCoordinate)
                .frame(height: 300)

            CircleImage(image: landmark.image)
                .offset(y: -130)
                .padding(.bottom, -130)

            VStack(alignment: .leading) {
                Text(landmark.name)
                    .font(.title)

                HStack(alignment: .top) {
                    Text(landmark.park)
                        .font(.subheadline)
                    Spacer()
                    Text(landmark.state)
                        .font(.subheadline)
                }
            }
            .padding()

            Spacer()
        }
        .navigationBarTitle(Text(landmark.name), displayMode: .inline)
    }
}

struct LandmarkDetail_Preview: PreviewProvider {
    static var previews: some View {
        LandmarkDetail(landmark: landmarkData[0])
    }
}
```

## 步骤9

在`SceneDelegate.swift`中，将应用程序的根视图切换为`LandmarkList`。

当在模拟器中独立运行(不是预览模式)时，您的应用程序将从`SceneDelegate`中定义的根视图开始。

> SceneDelegate.swift

```swift
import UIKit
import SwiftUI

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        // Use this method to optionally configure and attach the UIWindow `window` to the provided UIWindowScene `scene`.
        // If using a storyboard, the `window` property will automatically be initialized and attached to the scene.
        // This delegate does not imply the connecting scene or session are new (see `application:configurationForConnectingSceneSession` instead).

        // Use a UIHostingController as window root view controller
        if let windowScene = scene as? UIWindowScene {
            let window = UIWindow(windowScene: windowScene)
            window.rootViewController = UIHostingController(rootView: LandmarkList())
            self.window = window
            window.makeKeyAndVisible()
        }
    }

    // ...
}
```

![](https://docs-assets.developer.apple.com/published/2fbe6556c4/bfc1467b-e7a9-4a61-8051-50b95509c3ab.png)

## 步骤10

在`LandmarkList.swift`中，将当前`Landmark`传递到目标详情页。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        NavigationView {
            List(landmarkData) { landmark in
                NavigationLink(destination: LandmarkDetail(landmark: landmark)) {
                    LandmarkRow(landmark: landmark)
                }
            }
            .navigationBarTitle(Text("Landmarks"))
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
    }
}
```

![](https://docs-assets.developer.apple.com/published/2fbe6556c4/bfc1467b-e7a9-4a61-8051-50b95509c3ab.png)

## 步骤11

切换到实时预览以查看从列表导航到详情视图时，是否显示正确的地标。

![](https://docs-assets.developer.apple.com/published/5e3976774d/d90e14ef-fcfe-4ef4-9bf8-d050bc9a42a4.png)

# 第8节 动态生成预览

接下来，将向`LandmarkList_Previews`添加代码，以呈现不同设备大小的列表视图预览。默认情况下，预览以激活状态设备的大小呈现。可以通过调用`previewDevice（:）`修饰符方法来更改预览设备。

![](https://docs-assets.developer.apple.com/published/bf97f6f64d/475e4ac3-b605-4309-a294-e9d2efa6f1ab.png)

## 步骤1

首先，将当前列表预览更改为`iPhone SE`大小的渲染器。

您可以提供`Xcode`的`scheme`菜单中显示的任何设备的名称。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        NavigationView {
            List(landmarkData) { landmark in
                NavigationLink(destination: LandmarkDetail(landmark: landmark)) {
                    LandmarkRow(landmark: landmark)
                }
            }
            .navigationBarTitle(Text("Landmarks"))
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        LandmarkList()
            .previewDevice(PreviewDevice(rawValue: "iPhone SE"))
    }
}
```

![](https://docs-assets.developer.apple.com/published/fafa9c5e0e/89c590ba-a2e0-46bc-baca-28d09061782e.png)

## 步骤2

在`LandmarkList_Previews`中，使用设备名称数组作为数据，将`LandmarkList`嵌入`ForEach`实例中。

ForEach对集合的操作方式与list相同，这意味着您可以在任何可以使用子视图的地方使用它，例如在`stacks`、`list`、`group`等中。当数据元素是简单的值类型（如您在这里使用的字符串）时，可以使用\.self作为`identifier`的`key path`。


> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        NavigationView {
            List(landmarkData) { landmark in
                NavigationLink(destination: LandmarkDetail(landmark: landmark)) {
                    LandmarkRow(landmark: landmark)
                }
            }
            .navigationBarTitle(Text("Landmarks"))
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        ForEach(["iPhone SE", "iPhone XS Max"], id: \.self) { deviceName in
            LandmarkList()
                .previewDevice(PreviewDevice(rawValue: deviceName))
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/9093a60686/d6f82aa0-f308-4cdc-b942-ae9a4a8fa1f9.png)

## 步骤3

使用`previewDisplayName(_:)`修饰符将设备名称添加为预览的标签。

> LandmarkList.swift

```swift
import SwiftUI

struct LandmarkList: View {
    var body: some View {
        NavigationView {
            List(landmarkData) { landmark in
                NavigationLink(destination: LandmarkDetail(landmark: landmark)) {
                    LandmarkRow(landmark: landmark)
                }
            }
            .navigationBarTitle(Text("Landmarks"))
        }
    }
}

struct LandmarkList_Previews: PreviewProvider {
    static var previews: some View {
        ForEach(["iPhone SE", "iPhone XS Max"], id: \.self) { deviceName in
            LandmarkList()
                .previewDevice(PreviewDevice(rawValue: deviceName))
                .previewDisplayName(deviceName)
        }
    }
}
```

![](https://docs-assets.developer.apple.com/published/644f14f064/4190b243-af62-437b-a3e1-904d53224f06.png)

## 步骤4

您可以尝试使用不同的设备来比较视图的渲染，所有这些都来自画布。

![](https://docs-assets.developer.apple.com/published/8e37a60084/daf429bb-3b77-418f-ad13-aa4b9da71a7c.png)
