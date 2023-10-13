1. [Export Cordova project](#export-cordova-project)
2. [Configure platform](#configure-platform)
3. [Link the project with CAS mediation settings](#link-the-project-with-cas-mediation-settings)
4. [Add CAS settings resources](#add-cas-settings-resources)
5. [App Transport Security](#app-transport-security)
6. [URL Schemes](#url-schemes)
7. [Optional permissions](#optional-permissions)
8. [Wireless accessory](#wireless-accessory)
***

## Export Cordova project

1. Yo should have an installed version of npm and Cordova to work

2. Check your CAS settings before export. For the release version, the Validate Integration, Debug Mode and Test ad mode checkboxes should be disabled.

3. Compile a Cordova project  by going `Menu > Project > Export > iOS (Cordova)`

## Configure platform 
In your open command line, navigate to Your Project directory   
`cd your_project_path` and type command:   

`cordova platform add iOS` 

> [!IMPORTANT]  
> You must have installed Node.js and Cordova on your computer to complete `cordova platform add iOS` action.  
> [Install Node.js](https://nodejs.org/en/download)  
> [Install Cordova](https://cordova.apache.org/docs/en/10.x/guide/cli/)

After adding a platform, open `platform/ios/Project_Name.xcworkspace` in `XCode` for next steps.

## Link the project with CAS mediation settings
To link your project with the mediation settings, you need to have a registered account and an application in the CAS system.

🌟 **Note:** If you haven't created an CAS account and registered the app yet, now's a great time to do so.  
In a real app, it is important that you use your actual settings file and AdMob app ID.  
If you just want to experiment or test the SDK, you can skip adding settings resources and use the sample app ID shown below.  

1. Sign In https://cleveradssolutions.com.
2. Select the Applications section on the right panel.
3. Click the plus(**+**) button and follow the instructions on the form. It may take up to 30 minutes to register the app in the CAS system.
4. After the registration completed, click the **Action** button in the row of your application

![dashboardcasapps](https://user-images.githubusercontent.com/22005013/225905839-6b494a90-a400-49d9-a070-ae930e4ff225.jpg)  

## Add CAS settings resources
CAS uses a mediation configuration caching system to handle unexpected situations. We recommend that you regularly update this file to improve the stability of the mediation.
1. Click the **Download CAS settings** button.
2. A `cas_settings[settings_id].json` file will be downloaded. Please do not change the name of the file.  
The `[settings_id]` is the internal unique identifier of the resource.  
3. Drop settings to your project.
4. Link the file to **main resources bundle** `Project Settings > Build Phases > Copy Bundle Resources`.

> There can be several such settings files in one application if you use several Manager(Placement) IDs.

## App Transport Security
With the release of iOS 9 Apple introduced ATS, which requires apps to make secure network connections via SSL and enforces HTTPS connections through its requirements on the SSL version, encryption cipher, and key length. At this time, CAS highly recommends **disabling ATS** in your application. Please note that, while CAS fully supports HTTPS, some of our advertisers and 3rd party ad tracking providers do not. Therefore enabling ATS may result in a reduction in fill rate.  

#### Option 1: Disable ATS
In order to prevent your ads (and your revenue) from being impacted by ATS, please disable it by adding the following to your info.plist:
```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```
#### Option 2: Keep ATS Enabled & Add ATS Keys
If you still wish to keep ATS enabled with the integration, please add the following keys to your info.plist file:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
    <key>NSAllowsLocalNetworking</key>
    <true/>
    <key>NSAllowsArbitraryLoadsForMedia</key>
    <true/>
    <key>NSAllowsArbitraryLoadsInWebContent</key>
    <true/>
</dict>
```
The `NSAllowsArbitraryLoads` exception is required to make sure your ads are not impacted by ATS on iOS 9 devices, while `NSAllowsArbitraryLoadsForMedia` and `NSAllowsArbitraryLoadsInWebContent` are required to make sure your ads are not impacted by ATS on iOS 10 and later devices.

## URL Schemes
With the release of iOS 9, Apple also restricted usage of the canOpenURL: API, which CAS mediation networks uses to make decisions about whether or not we can land users in certain apps from our Dynamic End Cards (DECs).  
 
For example, one of our ad units could be for a new movie, and the associated DEC may present functionality to the user that allows them to send a tweet about it using the Twitter app.  
Note that if the schemes are not added, users will be taken to the app’s website instead, which may result in an undesirable user experience - having to login to the site, for example.  
In order to enable deep-linking for the apps the CAS uses, please add the following entry to your app's plist:
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>fb</string>
    <string>instagram</string>
    <string>tumblr</string>
    <string>twitter</string>
</array>
```

## Optional permissions
In iOS 10, Apple has extended the scope of its privacy controls by restricting access to features like the camera, photo library, etc. In order to unlock rich, immersive experiences in the SDK that take advantage of these services, please add the following entry to your apps plist:
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>Some ad content may require access to the photo library.</string>
<key>NSCameraUsageDescription</key>
<string>Some ad content may access camera to take picture.</string>
<key>NSMotionUsageDescription</key>
<string>Some ad content may require access to accelerometer for interactive ad experience.</string>
```

## Wireless accessory
Apple has introduced privacy settings to access WiFi details from iOS 12 onwards. To boost monetization and relevant user experience, we encourage sharing WiFi details for targeted advertising.
1. Log into you Apple developer account at https://developer.apple.com, and enable Wireless Accessory Configuration for the App ID
2. Go to `Project Settings > Select Your App Target > Signing & Capabilities` tab. 
3. Add capabilities bt clicking the "+" button and select Wireless Accessory Configuration.