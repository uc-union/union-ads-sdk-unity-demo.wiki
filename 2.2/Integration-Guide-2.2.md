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

## 2.1 初始化SDK

>注意：必须在所有广告SDK调用之前调用`AdSDK.start()`以启动和初始化广告SDK，建议放在初始化过程中。       

###2.1.1 条幅广告(Banner)

>注意：在onLoaded的时候要调用Banner的show方法，否则广告不会展示。         

条幅广告是以Android的`View`的形式提供,以方便应用开发者可以灵活的设置广告的位置和大小。

条幅广告的使用代码示例如下：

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

### 2.1.2 插屏广告(Interstitial)

广告SDK以弹出对话框或全屏UI的形式提供插屏广告。

插屏广告的使用代码示例如下： 

>注意：在onAdLoaded的时候要调用广告InterstitialAd的show方法，否则广告不会展示。   
    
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
### 2.1.3 原生广告(Native Ad)
原生广告是广告SDK提供的可定制性最强的广告，广告SDK只将广告相关的资源返回给应用开发者，由应用开发者自定义其位置，大小和排版。需要注意的是，由于广告SDK内部需要处理一些广告相关的事件，需要应用开发者 将最终展现广告的View与原生广告关联起来。    
原生广告在发起请求的时候如果指定广告的大小（广告封面大图的大小），广告SDK会找出与该尺寸最匹配的广告返回。   
原生广告的使用代码示例如下：   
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
详细实现可参考[Demo](https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs)。
