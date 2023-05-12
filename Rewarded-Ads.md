> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS). 

- [Load an Ad](#load-an-ad)
- [Ad Availability](#ad-availability)
- [Show the Ad](#Show-the-ad)
- [Ad events](#ad-events)
- [Muted Ads Sounds](#muted-ads-sounds)
- [Allow Interstitial ads](#allow-interstitial-ads)
***

Rewarded ads are ads that users have the option of interacting with in exchange for in-app rewards. 

This guide shows you how to integrate rewarded ads into a Construct3 app.

Enable Interstitial ads for your game in CAS Settings object:

![image](https://user-images.githubusercontent.com/68827643/232346812-da41fc5b-bb2b-43e1-9419-ee079874abbe.png) 

## Load an Ad
> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> By default, the **auto-load ads mode is used** and a load method does not need to be called.
> Call manual load ad before each show if you use Manual loading manager mode only.

![image](https://user-images.githubusercontent.com/68827643/232346961-b58c0afb-940d-49a7-ba4b-7aebe86394f1.png)

## Ad Availability
You can ask for the ad availability directly by calling the following method:

![image](https://user-images.githubusercontent.com/68827643/232346978-fe52921e-efef-4b4a-a54e-a5ad8a7b22a2.png)

## Show the Ad
To display the ad, call the following action:

![image](https://user-images.githubusercontent.com/68827643/232347098-d38f0d19-579a-467d-8b0f-e91dffedc847.png)

To check if ad is showing, call:

![image](https://user-images.githubusercontent.com/68827643/232347150-0e274918-1804-4229-a796-b47614d52e6b.png)

## Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event.

![image](https://user-images.githubusercontent.com/68827643/232347198-d7ec3b8e-18f9-41db-96d2-f5df80623860.png)

## Muted Ads Sounds
Sounds in Interstitial and Rewarded ads mute state. Disabled by default.  

![image](https://user-images.githubusercontent.com/68827643/232347216-d6ae1f76-4f57-41ab-b253-717f2801a4ee.png)

## Allow Interstitial ads
Sometimes a situation occurs when filling Rewarded ads is not enough, in this case, you can allow the display of Interstitial ads to receive a reward in any case.
This option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue.
Interstitial Ads does not require to watch the video to the end, but the OnRewardedAdCompleted event will be invoked in any case.

Change the flag at any time using the following checkbox in CAS Settings:

![image](https://user-images.githubusercontent.com/68827643/232347236-fc7483dc-23fa-4820-9847-243af28c1404.png)

***
>  🔗 **Done! What’s Next?**  
>
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)