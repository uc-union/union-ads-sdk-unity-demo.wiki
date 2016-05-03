# Union Ad SDK Integration Guide for Developers (Unity version） 

*** 

## 1.1 Download related materials for SDK and Demo
All related materials for all published versions of Union Ads Unity SDK are stored in [https://github.com/uc-union/union-ads-sdk-unity-demo/releases](https://github.com/uc-union/union-ads-sdk-unity-demo/releases "release page"), please download the latest version.     
AdSDKUnityPlugin.unitypackage includes related materials for SDK and Demo.   

## 1.2 Import materials and project configuration

Currently, Union Ad SDK supports three ad networks, Facebook, Google and Union. Developers can choose to integrate with one or more of them. 

When importing materials, developers can choose not to import some libraries based on their own needs. Unselect relevant materials when importing, if you don't need to integrate with a certain ad network. 

### 1.2.1 Union Ad Integration
  
Select unionads-x.x.x.jar when importing. 
    
### 1.2.2 Google Ad Integration
   
Select all aar files beginning with play-services when importing.    
      
### 1.2.3 Facebook Ad Integration    
 
1. Select audiencenetwork-xxx.jar when importing.          
2. Add the following sub-tags to the Application tag. 
```xml
<activity
  android:name="com.facebook.ads.InterstitialAdActivity"
  android:configChanges="keyboardHidden|orientation|screenSize" />
```

# 2. Ad API integration instructions

**For detailed API instructions, please go to  [[API instructions-2.2]]**

## 2.1 How to use API

>Noted：the AdSDK.start() must be called before any other APIs were called to start and initialized the ad SDK, which is recommended to be placed in the initialization process.        

###2.1.1 Banner

>Note: use AdView.show for onAdLoaded, otherwise ads cannot be displayed.         

Banner ad is provided to dvelopers in the form of Android View. Developers only need to set the display area for the ads. 

Examples for banner ad codes are listed below,

```c#
class SampleAdListener: AdListener
{
    private Banner mAd;
    public SampleAdListener(Banner ad) {  mAd = ad; }
    public virtual void onClicked(Ad ad) { }
    public virtual void onClosed(Ad ad) { }
    public virtual void onError(Ad ad, AdError error) { }
    public virtual void onLoaded(Ad ad) { mAd.show();  }
    public virtual void onOpened(Ad ad) { }
}

Banner banner = new Banner();
banner.setShowRect(new Rect(200, 0, 400, 100));
banner.setListener(new SampleAdListener(banner) );
AdRequest adRequest= new AdRequest.Builder()//
    .pub("ssr@debugbanner")//
    .build();
banner.load(adRequest);
```
More detail sample code, please refer to [Banner Demo](https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs#L39]
### 2.1.2 Interstitial

Interstitial ad is displayed in the form of an inserted UI (half screen dialog or full-screen UI). 

Examples for interstitial codes are listed below,

>Note: use InterstitialAd.show for onAdLoaded, otherwise ads cannot be displayed.   
    
```c#
class SampleAdListener: AdListener
{
    protected Interstitial mAd;
    public SampleAdListener(Interstitial ad) {  mAd = ad; }
    public virtual void onClicked(Ad ad) { }
    public virtual void onClosed(Ad ad) { }
    public virtual void onError(Ad ad, AdError error) { }
    public virtual void onLoaded(Ad ad) { mAd.show();  }
    public virtual void onOpened(Ad ad) { }
}

Interstitial interstitial = new Interstitial();  
interstitial .setListener(new SampleAdListener(interstitial ) );
AdRequest adRequest= new AdRequest.Builder()//
    .pub("ssr@debuginterstitial")//
    .build();
interstitial.load(adRequest);
```
More detail sample code, please refer to [Interstitial Demo](https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs#L54]
### 2.1.3 Native Ad
Native ads are the type of ads Ad SDK can offer, where developers enjoy the greatest flexibility. Ad SDK only returns the relevant sources of the ads to the developer, and developer himself would decide the placement, size and layout of the ads. It should be noted that, because the SDK needs to deal with some events related to the ads internally, developers should associate the final View of the ads to the native ads via setRelateView.

When Native ads send out requests containing specific size for the ads (the size of the cover image), the SDK would find the most suitable size of the ads to return to the developers.   

Noted: Invoke NativeAd.Show under it is onLoaded callback, or the Native ads would not show. 
Examples of native ad codes are as follows:
```c#
class SampleAdListener: AdListener
{
    protected NativeAd mAd;
    public SampleAdListener(NativeAd ad) {  mAd = ad; }
    public virtual void onClicked(Ad ad) { }
    public virtual void onClosed(Ad ad) { }
    public virtual void onError(Ad ad, AdError error) { }
  public virtual void onLoaded(Ad ad) {
        string title = mAd.getTitle();
        string description = mAd.getDescription();
        string iconUrl = mAd.getIconUrl();
        string coverUrl = mAd.getCoverUrl();
        //...show content or load image
 
  }
    public virtual void onOpened(Ad ad) { }
}

NativeAd nativeAd = new NativeAd();
nativeAd.setListener(new SampleAdListener(nativeAd));
AdRequest adRequest = new AdRequest.Builder()//
    .pub("ssr@debugnative")//
    //.withParams(AdRequestOption.newNativeBuilder()
     //.requestCoverImageSize(480, 320).build())//
    .build();
nativeAd.load(adRequest);
```
More detail sample code, please refer to [Native Demo](https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs#L72]
