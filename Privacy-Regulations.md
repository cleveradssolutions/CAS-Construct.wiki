> :zap: Before you start  
> Make sure you have correctly [initialize CAS](Initialize-CAS). 
***

CleverAdsSolutions requires you to set flags indicating whether users are in an age-restricted category.

## Prohibition on Personal Information from Children
Publishers may designate all inventory within their applications as being child-directed or as COPPA-applicable though our UI. Publishers who have knowledge of specific individuals as being COPPA-applicable should make use of the API discussed below to inform CAS and all downstream consumers of this information.  

![image](https://user-images.githubusercontent.com/68827643/232344018-0809084e-775d-4b4a-a7c6-2c0e6a3ea25a.png)

![image](https://user-images.githubusercontent.com/68827643/232344024-0e66ea36-9d5a-4efb-bb9c-266e493f26c9.png)

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Read more about [Children’s Online Privacy Protection Act (COPPA)](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/children%27s-privacy)

## Audience.CHILDREN
If you know that the user falls within an age-restricted category (i.e., under the age of 16), you must set the `CHILDREN` audience flag:

![image](https://user-images.githubusercontent.com/68827643/232344055-f64ec0b0-daa8-4a71-9318-da502ac1bb08.png)

It also allows application to comply with the Google Play Families Policy requirements:
 - Ads displayed to those users do not involve interest-based advertising or remarketing;
 - Ads displayed to those users present content that is appropriate for children;
 - Ads displayed to those users follow the Families ad format requirements;
 - Compliance with all applicable legal regulations and industry standards relating to advertising to children.

## Audience.NOT_CHILDREN
If you know that the user does not fall within an age-restricted category, you must set the `NOT_CHILDREN` audience flag:

![image](https://user-images.githubusercontent.com/68827643/232344085-a3feca34-4698-489a-890e-07a505709d74.png)

## Audience.UNDEFINED
The user's age has not been determined.

![image](https://user-images.githubusercontent.com/68827643/232344096-d4f53475-0cbe-440c-89e8-aa2b330362b3.png)

If your app's target age groups include both children and older audiences, any ads that may be shown to children must comply with Google Play's Families Ads Program.  
A neutral age screen must be implemented so that any ads not suitable for children are only shown to older audiences.  
A neutral age screen is a mechanism to verify a user's age in a way that doesn't encourage them to falsify their age and gain access to areas of your app that aren't designed for children, for example, an age gate.

***
>  🔗 **Done! What’s Next?**  
>
> - Follow the instructions below to implement Ad Formats:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Return Ads](App-Return-Ads)