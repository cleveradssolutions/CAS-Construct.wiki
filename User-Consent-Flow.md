> :zap: Before you start  
> Make sure you have correctly [Privacy Regulations](Privacy-Regulations). 

- [Add Apple User Tracking usage description](#add-user-tracking-usage-description)
- [Automatic consent flow](#automatic-consent-flow)
- [Custom Consent Logic](#custom-consent-logic)
  - [Consent in GDPR and Other regions](#consent-in-gdpr-and-other-regions)
  - [Multi-State Consumer privacy laws](#multi-state-consumer-privacy-laws)
***
In order for CAS and our ad providers to deliver ads that are more relevant to your users, as a mobile app publisher, you need to collect explicit user consent.

### 1. Asking Apple's user permission to track them or access their device’s advertising identifier
With iOS 14.5 and later, you need to receive the user’s permission through the AppTrackingTransparency framework in order to track them or access their device’s advertising identifier. 

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> If an iOS App does not present this request, the IDFA will automatically be zeroed out, which may lead to a significant loss in ad revenue.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Read more about Asking Permission to Track and AppTrackingTransparency Framework on [Apple developer page](https://developer.apple.com/app-store/user-privacy-and-data-use/)

### 2. Opt-in consent for the collection and use of personal data in the regions covered by GDPR, CCPA, LGPD, PIPEDA.
Any businesses established are required to comply with GDPR in Europe, CCPA in California, LGPD in Brazil, PIPEDA in Canada or risk facing heavy fines.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Keep in mind that it’s best to contact qualified legal professionals, if you haven’t done so already, to get more information and be well-prepared for compliance.  
> 
> Read more about:
> - GDPR - [General Data Protection Regulation](https://gdpr-info.eu)
> - CCPA - [The California Consumer Privacy Act](https://theccpa.org)
> - LGPD - [General Personal Data Protection Act](https://lgpd-brazil.info)
> - PIPEDA - [The _Personal Information Protection and Electronic Documents Act](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/)

To provide users of your app with a consent dialog, review the possible solutions and select one for your app.
 - Standalone CAS [Automatic Consent Flow](#automatic-consent-flow). This means you don't need to add anything else.
 - [CAS Unity Consent plugin](#cas-unity-consent-plugin). You can customize the dialogue to match the look and feel of your game.
 - [Custom Consent Logic](#custom-consent-logic) if you are using your own or a third-party party consent mechanism. 

## Add User Tracking usage description
To display the App Tracking Transparency authorization request for accessing the IDFA, update your `Info.plist` to add the [NSUserTrackingUsageDescription](https://developer.apple.com/documentation/bundleresources/information_property_list/nsusertrackingusagedescription) key with a custom message describing your usage. Below is an example description text:
```xml
<key>NSUserTrackingUsageDescription</key>
<string>Get ads that are more interesting and support keeping this app free by allowing tracking</string>
```
Some examples include:
- Your data will be used to provide you a better and personalized ad experience
- We try to show ads for apps and products that will be most interesting to you based on the apps you use
- This identifier will be used to deliver personalized ads to you
- This only uses device info for more interesting and relevant ads

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Name in Xcode Property List Editor: Privacy - Tracking Usage Description

### Localizing User Tracking usage description
To optimize performance and to improve the user experience, you can localize the `NSUserTrackingUsageDescription` string. Please follow the [Documentation > Xcode > Localization](https://developer.apple.com/documentation/xcode/localization) instructions to learn how to localize your app.  
The table below gives you a variety of localizations that you can use at your discretion. 

| Locale | Description |
| ----------- | ----------- |
| English (en) | Get ads that are more interesting and support keeping this app free by allowing tracking |
| German (de) | Erhalten Sie interessantere Anzeigen und unterstützen Sie die kostenlose Nutzung dieser Anwendung, indem Sie Tracking zulassen |
| French (fr) | Obtenez des publicités plus intéressantes et aidez à garder cette application gratuite en permettant le suivi |
| Spanish (es) | Obtenga anuncios que sean más interesantes y ayude a mantener esta aplicación gratuita al permitir el seguimiento |
| Ukrainian (uk) | Отримуйте більш цікаву рекламу та допомагайте цьому додатку залишатися безкоштовним, поділившись інформацією про пристрій |
| Russian (ru) | Получайте более интересную рекламу и помогайте этому приложению оставаться бесплатным, поделившись информацией о устройстве |

## Automatic consent flow
The automatic ask for consent from the user introduced in CAS 3.0. To get consent for collecting personal data of your users, we suggest you use a built-in Consent Flow, comes with a pre-made consent form that you can easily present to your users. That means you no longer need to create your own consent window.  

The user will see the consent flow when your app create CAS Manager.
### Overview flow
### Android Consent Flow

<img src="https://user-images.githubusercontent.com/22005013/218118535-3df0c988-93ab-435a-83e0-5f737f627a0b.jpg"  width="300" height="330">

#### iOS Consent Flow
![iOSConsentFlow](https://user-images.githubusercontent.com/22005013/218103785-ae6d0ad8-cc7a-41d6-9132-3dd2bfbdb8b1.jpg)

1. Pre-request user permission form for tracking.
2. System request from Apple App Tracking Transparency framework.
3. Opt-in consent for the collection and use of personal data in the regions covered by GDPR, CCPA, LGPD, PIPEDA.

#### Users will not see the ATT request if at least one of the following is true
- Users using iOS versions below 14.5
- Users who have indicated that they do not allow apps to ask to track them, by setting *Settings > Privacy, Allow Apps to Request to Track*
- Users with child accounts, or who are under age 18, who are signed in via their Apple ID
- Users who have already answered so far
- The app does not have a usage tracking description in **Info.plist** under `NSUserTrackingUsageDescription` key

#### Users will not see the Consent dialog if at least one of following is true
- Users located in regions that are not covered by information protection
- Users who are subject to COPPA restrictions.
- Users for whom consent is defined in the `CAS.MobileAds.settings.userConsent`

## Meta Audience Network Data Processing Options for Users in California
The CAS does not support your handling of CCPA opt-out values for Meta Audience Network, you must work directly with the network to  purposes of your obligations for CCPA compliance.  

## Custom Consent Logic
The following instructions apply if you are using your own or a third-party party consent mechanism. 

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> You must set the privacy options before creating the CAS Manager to disable the automatic CAS consent flow and advertising SDKs are initialized respecting the user's consent.

## Consent in GDPR and Other regions
CAS shares these set consent values via adapters to supported mediation partners.  

![image](https://user-images.githubusercontent.com/68827643/232344417-63838dd7-1be6-443c-8f0e-debc04173ec6.png)

![image](https://user-images.githubusercontent.com/68827643/232344425-ce0c34d1-0151-4293-bb7d-6cca0348d249.png)

If the user consents to interest-based advertising, set the user consent `ACCEPTED` flag:

![image](https://user-images.githubusercontent.com/68827643/232344439-c2e74311-44e0-40f7-9809-9d2cbe7b4282.png)

If the user does NOT consent to interest-based advertising, set the user consent `DENIED` flag:

![image](https://user-images.githubusercontent.com/68827643/232344450-4e53e57d-fc96-4cab-91b5-5fc0ea60b90b.png)

Once you set the consent value, CAS will continue to respect that value for the lifetime of your application or until the user consents to interest-based advertising.

## Multi-State Consumer privacy laws
California and Virginia laws may require you to display a “Do Not Sell or Share My Personal Information” link or provide other options to users located in those states to opt out of interest-based advertising. You must set a flag that indicates whether users in those states opt out of interest-based advertising or the sale or share of personal information for interest-based advertising.

![image](https://user-images.githubusercontent.com/68827643/232344617-0586ac8a-e676-4800-afcd-43085ba86e64.png)

![image](https://user-images.githubusercontent.com/68827643/232344628-2c96a7a2-7b6c-4a33-a2fa-9b9bd915f1e2.png)

If a user does NOT opt out of interest-based advertising, set the `OPT_IN_SALE` flag: 

![image](https://user-images.githubusercontent.com/68827643/232344661-0f8af068-1855-43af-84f9-c3245cdf67cc.png)

If a user does opt out of interest-based advertising, set the `OPT_OUT_SALE` flag:

![image](https://user-images.githubusercontent.com/68827643/232344670-139b10eb-68d8-426d-bedf-bbc820019fb3.png)

You do not need to set this flag for users who are outside California. If you do set this flag for such users, this will not impact how ads are served to them.

***
>  🔗 **Done! What’s Next?**  
>
> - Follow the instructions below to implement Ad Formats:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Return Ads](App-Return-Ads)