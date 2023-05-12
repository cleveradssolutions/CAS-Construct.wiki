[CAS Base]: https://cleveradssolutions.com
[Google Ads]: https://admob.google.com/home
[Unity Ads]: https://unity.com/solutions/unity-ads
[IronSource]: https://www.ironsrc.com
[AdColony]: https://www.adcolony.com
[Kidoz]: https://kidoz.net
[SuperAwesome]: https://www.superawesome.com
[Vungle]: https://vungle.com
[AppLovin]: https://www.applovin.com
[InMobi]: https://www.inmobi.com
[Meta AN]: https://www.facebook.com/business/marketing/audience-network
[MyTarget]: https://target.my.com
[Mintegral]: https://www.mintegral.com
[Pangle]: https://www.pangleglobal.com
[Tapjoy]: https://www.tapjoy.com
[Yandex Ads]: https://yandex.com/dev/mobile-ads
[Chartboost]: https://www.chartboost.com
[DigitalTurbine]: https://www.digitalturbine.com

> :zap: Before you start  
> Make sure you have correctly [setup project](Project-Setup).  

1. [Add CAS Base](#add-cas-base)
2. [Set Manager Ids](#manager-ids)
2. [Select ad formats to use](#select-ad-formats-to-use)
4. [Select target audience](#select-target-audience)
3. [Add Ads Solution](#add-ads-solution)
***

## Add CAS base
1. Double-click on layout to add a new object
2. Find CleverAdsSolutions in `MONETIZATION`
3. Click Insert

> ⭐ Note that CAS base has no networks within, it’s just a settings component. To add Ads Solutions go [here](#add-ads-solution).

## Manager Ids
In most cases, a CAS Manager Id is the same as the Android App's package name, and the iOS App's store Id.
- A [package name](https://developer.android.com/studio/build/application-id) uniquely identifies your app on the device and in the Google Play Store.
- The store ID of an iOS app uniquely identifies your app in the Apple App Store.
- You can find an app's store ID in the URL of your app’s Apple App Store listing. For example, the URL of an app page is `apps.apple.com/us/app/id123456789`. The app's store ID is `123456789`.
-  If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). 
- In a real app, it is important that you use your actual CAS manager ID.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> You must define all identifiers that will be used in the application for each platform.

## Select ad formats to use
To improve the performance of your application, we recommend that you only allow ad types that will actually be used in the application.  

![image](https://user-images.githubusercontent.com/68827643/231693802-3539ab47-83ce-45ec-83c1-ba741d008218.png) 

Your choice helps us configuring mediation in the most effective way for you, depending on the chosen ad formats.  

## Select target audience
Select the audience your game is targeting.  
The changing audience will change the availability of the mediation network dependency.  
- Mixed - The app is intended for audiences of all ages.
- Children - Children restrictions and Google Families Ads Program participation apply to this app. Audience under 12 years old.
- NotChildren - Audience over 12 years old only. There are no restrictions on ad filling.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Follow the instructions provided in the settings window.   
> Read more about [COPPA compliance](Privacy-Regulations).

## Add Ads Solution
Clever Ads Solutions provide ready-made solutions for you to choose from.
- An **Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
- A **Families Ads Solutions** designed for applications tagged at a children's audience.  
  - For Android, solution is fully compatible with apps in the [Google Plays Families Policy](Google-Plays-Families-Policy).
  - For iOS, solution is NOT intended for apps in [Apple Kids Category](Apple-Kids-Category).

1. Double-click on layout to add a new object
2. Find Optimal or Families Ads Solutions component  in `MONETIZATION`
3. Click Insert

In the following table, you can see all the ad networks supported by Clever Ads Solutions. And a list of partners that are included in the Optimal and Families Ads solutions.  

| Network | Banner | Interstitial | Rewarded | Optimal | Families |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|
| [CAS Base] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [Google Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [Unity Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [IronSource] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [AdColony] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [Vungle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [InMobi] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: |
| [MyTarget] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [Mintegral] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [Pangle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [Yandex Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [Tapjoy] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [AppLovin] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | iOS Only |
| [Meta AN] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: |
| [Kidoz] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: |
| [SuperAwesome] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: |
| [Chartboost] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: |
| [DigitalTurbine] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: |

***
> 🔗 **Done! What’s Next?**  
>
> - Check how to build a project for [Android](Include-Android) or [iOS](Include-iOS) Platform
> - Set [your own ads](Initialize-CAS) using Construct3.