> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS).  

- [Enable the ad](#enable-the-ad)
- [Ad events](#ad-events)
***

### Enable the ad

The Return Ads which is displayed once the user returns to your application after a certain period of time.
To minimize the intrusiveness, short time periods are ignored.
Return ads are disabled by default.
Enable Interstitial ads for your game in CAS Settings object:

![image](https://user-images.githubusercontent.com/68827643/232347976-c096aff7-a31d-4e03-abb6-77eda57e6059.png)

### Ad events
To further customize the behavior of your ad, you can hook into a number of events in the ad's lifecycle: loading, opening, closing, and so on. Listen for these events by registering a delegate for the appropriate event.

![image](https://user-images.githubusercontent.com/68827643/232348021-bed516fa-c52f-41d2-bd8d-10a11652b441.png)

***
> 🔗 **Done! What’s Next?**  
> 
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)