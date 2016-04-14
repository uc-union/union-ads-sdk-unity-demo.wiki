# Union广告SDK开发者接入文档(Unity版） 

*** 

## 1.1下载SDK及Demo相关物料。
Union Ads Unity SDK所有已发布版本相关的所有物料都存储在[https://github.com/uc-union/union-ads-sdk-unity-demo/releases](https://github.com/uc-union/union-ads-sdk-unity-demo/releases "release发布页")，请下载最新版本。    
AdSDKUnityPlugin.unitypackage包含了SDK及Demo相关物料。   

## 1.2 导入物料及工程配置
目前Union广告SDK支持Facebook, Google和Union三个广告网络，开发者可以选择性的接入其中的一个或多个。
导入物料时可按照自身接入需求取消对某些库的导入，如果不需要接入某个广告网络，则可以在导入时取消勾选相关物料。

### 1.2.1 Union Ad接入     
  
导入时勾选unionads-x.x.x.jar。    
    
### 1.2.2 Google Ad接入    
   
导入时勾选所有以play-services开头的所有aar文件。     
      
### 1.2.3 Facebook Ad接入    
 
1. 导入时勾选audiencenetwork-xxx.jar。           
2. 在Application标签中加入以下子标签：    
```xml
<activity
  android:name="com.facebook.ads.InterstitialAdActivity"
  android:configChanges="keyboardHidden|orientation|screenSize" />
```

# 2. 广告API接入说明

**详细的API说明详见 [[API说明-2.2]]**

## 2.1 How to use API

>Noted：the AdSDK.start() must be called before all ad SDK were called to start and initialized the ad SDK, which is recommended to be placed in the initialization process.        

###2.1.1 Banner

>Note: use AdView.show for onAdLoaded, otherwise ads cannot be displayed.         

Banner ad is provided to dvelopers in the form of Android View. Developers only need to set the display zone for the ads. 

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

### 2.1.2 Interstitial

Interstitial ad is displayed in the form of an inserted UI (half screen dialog box or full-screen UI). 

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
### 2.1.3 Native Ad
Native ads are the type of ads Ad SDK can offer, where developers enjoy the greatest flexibility. Ad SDK only returns the relevant sources of the ads to the developer, and developer himself would decide the placement, size and layout of the ads. It should be noted that, because the SDK needs to deal with some events related to the ads internally, developers should associate the final View of the ads to the native ads via setRelateView.
When Native ads send out requests containing specific size for the ads (the size of the image on the cover), the SDK would find the most suitable size of the ads to return to the developers.   
Noted: Use NativeAd Show when it is onLoaded, or the Native ads would not show. 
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
Refer to Demo for details.[Demo](https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs)。
