## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Interstitial ad is displayed in the form of an inserted UI (half screen dialog box or full-screen UI).

Example codes are listed below, for a complete example please refer to **[interstitial-demo][interstitial-demo]**

```cs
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


> NOTE:

> 1. You should invoke `show()` in **InterstitialAd** when `onAdLoaded` is called back, or Interstitial will not show correctly.

> 2. **ssr@debuginterstitial** is a test id, **be sure that use the one which developer applied for in product code**.

## DEMO

Once you run the [demo project][demo-project-link] and show the interstitial ad, you should see something like this:

![interstitial-example](https://raw.githubusercontent.com/wiki/uc-union/union-ads-sdk-unity-demo/res/ui.png)


[interstitial-demo]: https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs#L82
[demo-project-link]: https://github.com/uc-union/union-ads-sdk-unity-demo
