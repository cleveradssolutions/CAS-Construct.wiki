> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).

- [Initialize MediationManager](#initialize-mediationmanager)
- [Ads processing](#ads-processing)
- [Targeting options](#targeting-options)
***

# Initialize MediationManager
To display ads, you must initialize the mediation manager with a unique `managerID`.   
This needs to be done only once for each manager, ideally at app launch.  

![image](https://github.com/user-attachments/assets/ea0d2881-25a0-4c33-8b6b-9a93cea8a766)

For example:

![image](https://github.com/user-attachments/assets/045394e3-e3e3-4d23-bc85-527d737a2d80)

You can use On Initialized event to add your own actions after the manager is initialized:

![image](https://github.com/user-attachments/assets/11266c3d-7c28-4dd6-9bcb-b803b6ac62b0)

## Ads processing
CAS have functionality to limit the processing of specific `AdType`.  
This can be useful when you need to improve application performance by turning off unused formats.  
Or if you have determined that the user will no longer need to be shown ads, for example after purchase.   
The default ad type activity is selected in the [settings window](Configuring-SDK#allowed-ads-types-in-app).  
However, the state can be changed after initialization using the following event:

![image](https://github.com/user-attachments/assets/e1eac529-5001-4b27-a336-90ce65e1bb43)

![image](https://github.com/user-attachments/assets/93e8b60a-fb03-4ab0-8418-f1aee43737a9)

## Targeting options
You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.

Set user gender using the following method:

![image](https://github.com/user-attachments/assets/459be4f6-4e29-4492-be3b-0a04865b98ac)

![image](https://github.com/user-attachments/assets/eab4dbdb-0138-4500-b976-af2a581426c0)

Set user age with limitation 1-99 and 0 is 'unknown' using the following method:

![image](https://github.com/user-attachments/assets/cf4f59fe-62b3-4019-99af-a1bfe1d7c908)

![image](https://github.com/user-attachments/assets/533edaae-aa82-4d52-90ef-a1a994450e87)

***
>  🔗 **Done! What’s Next?**  
>
> - Follow the instructions below to Test the integration:
>   - [Enabling test ads](Enabling-test-ads)
>   - [Verify Integration](Verify-Integration)
> - Learn about [Privacy Regulations](Privacy-Regulations)