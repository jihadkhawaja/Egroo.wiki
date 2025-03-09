# Documentation

## Requirements
- **dotnet 8.0**, You can use [Visual Studio 2022 17.4 or higher](https://visualstudio.microsoft.com/downloads/) or install [dotnet-8.0 SDK and runtime](https://dotnet.microsoft.com/en-us/download/) and use your favorite editor like [Visual Studio Code](https://code.visualstudio.com/) (Required)
- **.NET Multi-platform App UI development (MAUI)** workload

## Dependencies
- [Egroo Client](https://www.nuget.org/packages/jihadkhawaja.chat.client) NuGet Package

## Supported Platforms
- Windows 7 or higher
- macOS 11 or higher
- Android 7.0 (API 24) or higher
- iOS 14 or higher

## Usage
### Solution (.sln)
- Inside the solution apply this command in the developer console in Visual Studio when you first launch the project or in a terminal inside project **src** folder root.
```
dotnet workload restore
dotnet restore
```

### UI Components
Refer to [MudBlazor docs](https://mudblazor.com/docs/overview) for components documentation.

#### Theme
Refer to [MudBlazor customization](https://mudblazor.com/customization/overview#variables) for theming documentation.
You can change it in the [MainLayout](https://github.com/jihadkhawaja/Egroo/blob/dfde04488204e7e48fd0271986dc1b84b1277a1e/src/Egroo.UI/Constants/Theme.cs#L5)

#### Common Issues
- If you couldn't deploy the application make you sure you uninstall the old one and then try again and check the deploy option in the build configuration manager.
- Can't connect on the Android emulator device? Make sure you use your **IPv4 address** instead of "localhost" on the **Server** (launchSettings.json -> applicationUrl) and **Client** ([Source.cs](https://github.com/jihadkhawaja/Egroo/blob/main/src/Egroo.UI/Constants/Source.cs) -> HubConnectionURL) and **android:usesCleartextTraffic="true"** exist in your android manifest.xml [here](https://github.com/jihadkhawaja/Egroo/blob/development-maui/src/Egroo.MAUI/Platforms/Android/AndroidManifest.xml#L4)
