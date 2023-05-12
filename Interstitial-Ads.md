> :zap: Before you start  
> Make sure you have correctly [Initialize Manager](Initialize-CAS). 

- [Load an Ad](#load-an-ad)
- [Ad Availability](#ad-availability)
- [Show the Ad](#show-the-ad)
- [Ad events](#ad-events)
- [Minimum interval between impressions](#minimum-interval-between-impressions)
- [Muted Ads Sounds](#muted-ads-sounds)
- [Some best practices](#some-best-practices)
***

Interstitial ads are full-screen ads that cover the interface of their host app. They're typically displayed at natural transition points in the flow of an app, such as during the pause between levels in a game. When an app shows an interstitial ad, the user has the choice to either tap on the ad and continue to its destination or close it and return to the app.

This guide explains how to integrate interstitial ads into a Construct3 app.

Enable Interstitial ads for your game in CAS Settings object:

![image](https://user-images.githubusercontent.com/68827643/232346133-94ce1c8c-952f-4d0f-a5fc-2dc9595dda21.png)

## Load an Ad
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> By default, the auto-load ads mode is used and a load method does not need to be called. Call manual load ad before each show if you use Manual loading manager mode only.

![image](https://user-images.githubusercontent.com/68827643/232346193-b2a4ef43-03a7-4c77-9db3-f6fb4f643403.png)

## Ad Availability
You can ask for the ad availability directly by calling the following method:

![image](https://user-images.githubusercontent.com/68827643/232346234-f6190a60-8296-47cd-9d6d-a6ca02c790d7.png)

## Show the Ad
To display the ad, call the following action:

![image](https://user-images.githubusercontent.com/68827643/232346271-b7844012-1c07-42bc-8819-e8e2a82a4156.png)

To check if ad is showing, call:

![image](https://user-images.githubusercontent.com/68827643/232346281-0d9ee14f-00b2-4fcd-a5d7-645de386ddaa.png)

## Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event.

![image](https://user-images.githubusercontent.com/68827643/232346299-9ea96339-cf12-4e52-8076-90d4adf4ee84.png)

## Minimum interval between impressions
You can limit the posting of an interstitial ad to a period of time in seconds after the ad is closed, during which display attempts will fail. That the interval starts only after the Interstitial Ad closes OnInterstitialAdClosed.
During interval after ad closed, display attempts will fire event OnInterstitialAdFailedToShow with AdError.IntervalNotYetPassed.

Change the interstitial ad impression interval using the following action:

![image](https://user-images.githubusercontent.com/68827643/232346326-58510f03-bf77-49a7-acac-034301842ef7.png)

![image](https://user-images.githubusercontent.com/68827643/232346330-2dc602a8-f386-4a29-9ddb-c362f13e0bde.png)

If you need to wait for a period of time after the start of the game or after showing a Rewarded Ad until next Interstitial Ad impression then please call the following action:

![image](https://user-images.githubusercontent.com/68827643/232346344-8ace18ec-566b-48c5-82b7-b26f6e35507f.png)

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> We recommend define the interstitial ad impression interval once before mediation manager is initialized to be able to override the value remotely via the web interface.

![image](https://user-images.githubusercontent.com/68827643/232346353-c5cdc053-10b5-4dc5-a76a-0f514df74eac.png)

## Muted Ads Sounds
Sounds in Interstitial and Rewarded ads mute state. Disabled by default.  

![image](https://user-images.githubusercontent.com/68827643/232346374-ea2ccf9d-44b5-4868-bf88-a158e73a0288.png)

## Some best practices
- **Consider whether interstitial ads are the right type of ad for your app.**  
Interstitial ads work best in apps with natural transition points. The conclusion of a task within an app, such as sharing an image or completing a game level, creates such a point. Because the user is expecting a break in the action, it's easy to present an interstitial ad without disrupting their experience. Make sure you consider at which points in your app's workflow you'll display interstitial ads and how the user is likely to respond.  
- **Remember to pause the action when displaying an interstitial ad.**  
There are a number of different types of interstitial ads: text, image, video, and more. It's important to make sure that when your app displays an interstitial ad, it also suspends its use of some resources to allow the ad to take advantage of them. For example, when you make the call to display an interstitial ad, be sure to pause any audio output being produced by your app. You can resume playing sounds in the `OnInterstitialAdClosed` event handler, which will be invoked when the user has finished interacting with the ad. In addition, consider temporarily halting any intense computation tasks (such as a game loop) while the ad is being displayed. This will make sure the user doesn't experience slow or unresponsive graphics or stuttered video.
- **Don't flood the user with ads.**  
While increasing the frequency of interstitial ads in your app might seem like a great way to increase revenue, it can also degrade the user experience and lower clickthrough rates. Make sure that users aren't so frequently interrupted that they're no longer able to enjoy the use of your app.

***
>  🔗 **Done! What’s Next?**  
>
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Rewarded Ads](Rewarded-Ads)