# Documentation

## Requirements
- **dotnet 7.0**, You can use [Visual Studio 2022 17.4 or higher](https://visualstudio.microsoft.com/downloads/) or install [dotnet-7.0 SDK and runtime](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) and use your favorite editor like [Visual Studio Code](https://code.visualstudio.com/) (Required)
- **.NET Multi-platform App UI development (MAUI)** workload

## Dependencies
- [MobileChat Client](https://www.nuget.org/packages/jihadkhawaja.mobilechat.client) NuGet Package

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
- Set multiple project startup by right clicking the solution and then properties and select multiple startup project. Select MobileChat.MAUI and MobileChat.Server to start, Position the MobileChat.Server above MobileChat.MAUI to start before it.

### Client
1. Install the MAUI preview package when installing the Visual Studio 2022 Preview
2. Set the Hub Connection URL [here](https://github.com/jihadkhawaja/MobileChat/blob/development-maui/src/MobileChat.MAUI/MauiProgram.cs#L18)

#### UI Components
Refer to [MudBlazor docs](https://mudblazor.com/docs/overview) for components documentation.

#### Theme
Refer to [MudBlazor customization](https://mudblazor.com/customization/overview#variables) for theming documentation.
You can change it in the [MainLayout](https://github.com/jihadkhawaja/MobileChat/blob/development-maui/src/MobileChat.MAUI/Shared/MainLayout.razor#L7)

#### Common Issues
- If you couldn't deploy the application make you sure you uninstall the old one and then try again and check the deploy option in the build configuration manager.
- Can't connect on the Android emulator device? Make sure you use your **IPv4 address** instead of "localhost" on the **Server** (launchSettings.json -> applicationUrl) and **Client** ([Source.cs](https://github.com/jihadkhawaja/MobileChat/blob/main/src/MobileChat.UI/Constants/Source.cs) -> HubConnectionURL) and **android:usesCleartextTraffic="true"** exist in your android manifest.xml [here](https://github.com/jihadkhawaja/MobileChat/blob/development-maui/src/MobileChat.MAUI/Platforms/Android/AndroidManifest.xml#L4)
