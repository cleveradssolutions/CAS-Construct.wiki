> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS). 

- [Ad size](#ad-size)
  - [Adaptive Banners](#adaptive-banners)
- [Load an Ad](#load-an-ad)
- [Ad Availability](#ad-availability)
- [Display the Ad](#display-the-ad)
- [Ad events](#ad-events)
- [Ad position](#ad-position)
- [Ad refresh rate](#ad-refresh-rate)
***

Banner ads are rectangular image or text ads that occupy a spot on screen. They stay on screen while users are interacting with the app, and can refresh automatically after a certain period of time. If you're new to mobile advertising, they're a great place to start.  

This guide shows you how to integrate banner ads from CAS into a Unity app. In addition to code snippets and instructions, it also includes information about sizing banners properly.  

Enable Banner Ads (First switch) for your game in CAS settings object:

![image](https://user-images.githubusercontent.com/68827643/232345306-91a4a40b-18f0-43cb-9fe9-91f6a4fa4073.png)

## Ad size

By default, CAS uses banner ads with MREC size, but you can change it manually if you need:

![image](https://user-images.githubusercontent.com/68827643/232345366-6b5a32c7-7949-4c33-968c-4c4a79b3f2ad.png)

![image](https://user-images.githubusercontent.com/68827643/232345370-ee61c3bd-b871-44d0-917b-da501d308a08.png)

| Size in dp (WxH) |      Description     |    Availability    |  AdSize |
|:----------------:|:--------------------:|:------------------:|:----------------:|
|      320x50      |    Standard Banner   | Phones and Tablets |      Banner      |
|      728x90      |    IAB Leaderboard   |       Tablets      |    Leaderboard   |
|      300x250     | IAB Medium Rectangle | Phones and Tablets | MediumRectangle |
| Adaptive | Adaptive banner | Phones and Tablets | AdaptiveBanner |
| 320x50 or 728x90 | Smart Banner | Phones and Tablets | SmartBanner |

>❕ Typically, Smart Banners on phones have a `Banner` size. Or on tablets a `Leaderboard` size.

### Adaptive banners 
Adaptive banners are the next generation of responsive ads, maximizing performance by optimizing ad size for each device.  
To pick the best ad size, adaptive banners use fixed aspect ratios instead of fixed heights. This results in banner ads that occupy a more consistent portion of the screen across devices and provide opportunities for improved performance.
- The height of adaptive banners cannot be less than 50 dp and more than 250 dp.  
- The width of adaptive banners cannot be less than 300 dp.  
- The adaptive banners use fixed aspect ratios instead of fixed heights.

> ⭐ After changing the screen orientation, the width of the banner changes automatically to the current screen width. This will destroy the current ad content and load a new one.

## Load an Ad
**:star:** By default, the auto-load ads mode is used and a load method does not need to be called.  
If you use Manual loading in CAS settings then please call load after manager inits.

![image](https://user-images.githubusercontent.com/68827643/232345466-0d079c13-3ca2-47e6-96f5-a0bd1b9f69d9.png)

OR

![image](https://user-images.githubusercontent.com/68827643/232345474-a6e1d18e-446e-4c63-8573-af187ae4b06c.png)

![image](https://user-images.githubusercontent.com/68827643/232345476-170f4de6-af67-465f-bdd7-20f8926b7d2c.png)

Also you can use the load for cancel current impression and load next ad.

![image](https://user-images.githubusercontent.com/68827643/232345486-57087add-0447-4c7f-bec6-a883175b3e7b.png)

## Ad Availability
You can ask for the ad availability directly by calling the following event:

![image](https://user-images.githubusercontent.com/68827643/232345519-04ebb7f4-71e0-4420-80eb-73e7b803ec6d.png)

## Display the Ad
The newly created AdView has an inactive state.
When you are ready to show the ad on the screen, simply call the following action:

![image](https://user-images.githubusercontent.com/68827643/232345557-35dae9cb-7ce1-486a-b697-345ed4aa4295.png)

When you need to hide AdView from the user, just deactivate it:

![image](https://user-images.githubusercontent.com/68827643/232345593-4884e149-17a3-419a-a60f-28fdf9a0d010.png)

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> You can change the banner's activity even if it is not ready to be shown yet. When the ad is ready, banner will shown automatically.

Also, you can check if banner is showing by:

![image](https://user-images.githubusercontent.com/68827643/232345742-e972e9e9-c520-42dd-aa83-e32875764d1f.png)

## Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event

![image](https://user-images.githubusercontent.com/68827643/232345767-13a1c2fb-f16b-4dd1-af01-998189b25574.png)

## Ad position
The position where the banner ad should be placed. The CAS.AdPosition enum lists the valid ad position values.
By default, the banner ad is centered at the bottom.
Changing the position of a banner ad does not destroy the current banner or load a new one.

Change the banner position on screen using the following action:

![image](https://user-images.githubusercontent.com/68827643/232345884-dbf7b808-74e9-4b33-b102-abf6f2d28da7.png)

![image](https://user-images.githubusercontent.com/68827643/232345916-6d11d32a-8387-453e-94ed-4a304259b114.png)

## Ad Refresh rate
An ad unit’s automatic refresh rate (in seconds) determines how often a new ad request is generated for that ad unit.
We recommended using refresh rate 30 seconds. However, you can choose any value you want longer than 10 seconds. 

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Ad requests should not be made when the device screen is turned off.  

Change the banner automatic refresh rate using the following action:

![image](https://user-images.githubusercontent.com/68827643/232345952-9d03a7c8-ea06-4a69-8159-778708fe5b62.png)

![image](https://user-images.githubusercontent.com/68827643/232345960-b04fedbe-4fb0-44f3-81f4-9ee2b335a8cd.png)