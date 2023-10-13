> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup) and [linked the project](Link-the-Project).
***

## Build a Construct3 project
Due to Construct3 features, for now the engine can’t detect CAS plugin in preview mode, so it’s necessary to build an apk file to check mediation properly work. To create an apk file with detected CAS plugin, follow next steps:
1. Yo should have an installed version of npm and Cordova to work

2. Check your CAS settings before export. For the release version, the Validate Integration, Debug Mode and Test ad mode checkboxes should be disabled.

3. Compile a Cordova project  by going `Menu > Project > Export > Android (Cordova)`

4. Open the console and change current directory to exported Cordova project folder

5. Input `cordova platform add android` in console. After that CAS plugin should be pulled in. If it didn’t, then input `cordova platform remove android` and try to add android again

> [!IMPORTANT]  
> You must have installed Node.js and Cordova on your computer to complete `cordova platform add android` action.
> Follow this link to [Install Node.js](https://nodejs.org/en/download)
> Follow this link to [Install Cordova](https://cordova.apache.org/docs/en/10.x/guide/cli/)

6. Open compiled project in Android Studio

7. Open `Gradle/Wrapper/gradle-wrapper.porperties` and add: https://services.gradle.org/distributions/gradle-7.4-all.zip

## Add CAS settings resources for Android application
CAS uses a mediation configuration caching system to handle unexpected situations. 
1. Click **Download CAS settings** button.
2. A `cas_settings[settings_id].json` file will be downloaded.
3. Move your config file into the **module (app-level)** `/src/res/raw/` directory of your exported cordova project.

![dashboardcasapps](https://user-images.githubusercontent.com/22005013/225905839-6b494a90-a400-49d9-a070-ae930e4ff225.jpg)  

### What do you need to know about this config file?
- The CAS config file contains unique, but non-secret identifiers for your project. 
- The configuration file is updated frequently, so we recommend that you regularly download the latest file for each new release.
- Please do not change the name of the file. Make sure the config file name is not appended with additional characters, like `(2)`.
- The `[settings_id]` is the internal unique identifier of the resource.  
- If you have multiple CAS manager IDs in your project, you must associate each CAS ID with a registered app in the CAS console so that each app can have its own `cas_settings[settings_id].json` file.

***
> 🔗 **Done! What’s Next?**  
>
> - Check how to [build a project](Build-Features) for Android Platform
> - Set [your own ads](Initialize-CAS) using Construct3.