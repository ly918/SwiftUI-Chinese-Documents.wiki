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







