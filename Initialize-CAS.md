> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).

- [Initialize MediationManager](#initialize-mediationmanager)
- [Ads processing](#ads-processing)
- [Targeting options](#targeting-options)
***

# Initialize MediationManager
To display ads, you must initialize the mediation manager with a unique `managerID`.   
This needs to be done only once for each manager, ideally at app launch.  

![image](https://github.com/VladShin/Test-Repository/assets/68827643/20d88833-de94-4c81-a592-a19b0cf9ba84)

For example:

![image](https://github.com/VladShin/Test-Repository/assets/68827643/c613ac6c-2780-4773-8312-02af98e87b29)

You can use On Initialized event to add your own actions after the manager is initialized:

![image](https://github.com/VladShin/Test-Repository/assets/68827643/124429c2-f8b7-4a42-98c1-b5d031347df0)

## Ads processing
CAS have functionality to limit the processing of specific `AdType`.  
This can be useful when you need to improve application performance by turning off unused formats.  
Or if you have determined that the user will no longer need to be shown ads, for example after purchase.   
The default ad type activity is selected in the [settings window](Configuring-SDK#allowed-ads-types-in-app).  
However, the state can be changed after initialization using the following event:

![image](https://github.com/VladShin/Test-Repository/assets/68827643/9f3b6005-6e63-47e0-a542-92540268f0fa)

![image](https://github.com/VladShin/Test-Repository/assets/68827643/3e157f82-0cc4-4dd8-aad3-7ea0e2028236)

## Targeting options
You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.

Set user gender using the following method:

![image](https://github.com/VladShin/Test-Repository/assets/68827643/f121853d-3c29-4fb4-b841-bb032856b8c0)

![image](https://github.com/VladShin/Test-Repository/assets/68827643/e55de1eb-a5db-47b7-b87d-84a2e7136443)

Set user age with limitation 1-99 and 0 is 'unknown' using the following method:

![image](https://github.com/VladShin/Test-Repository/assets/68827643/cb8d7799-2dbe-4119-b549-eaf9bf1121b7)

![image](https://github.com/VladShin/Test-Repository/assets/68827643/3568579e-8599-4558-a24f-4f7c0c8d1de1)

***
>  🔗 **Done! What’s Next?**  
>
> - Follow the instructions below to Test the integration:
>   - [Enabling test ads](Enabling-test-ads)
>   - [Verify Integration](Verify-Integration)
> - Learn about [Privacy Regulations](Privacy-Regulations)