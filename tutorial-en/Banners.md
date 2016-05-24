## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Banner ad is provided to dvelopers in the form of Android `View`. Developers can set its placement and size with great flexibility.

Example codes are listed below, for a complete example please refer to **[Banner Demo][banner-demo]**

```java
final BannerAdView adView = new BannerAdView(MainActivity.this);
adView.setAdListener(new AdListener() {
    @Override
    public void onAdLoaded(UnionAd ad) {
    }
    @Override
    public void onAdClosed(UnionAd ad) {
    }
    @Override
    public void onAdShowed(UnionAd ad) {
    }
    @Override
    public void onAdClicked(UnionAd ad) {
    }
    @Override
    public void onAdError(UnionAd ad, AdError adError) {
    }
});
AdRequest adRequest = AdRequest.newBuilder()
        .pub("ssr@debugbanner")
        .build();
adView.loadAd(adRequest);
```

> NOTE:

> 1. **ssr@debugbanner** is a test id, **be sure that use the one which developer applied for in product code**.

## DEMO

Once you run the [demo project][demo-project-link] and show the banner ad, you should see something like this:

![banner-example](https://raw.githubusercontent.com/wiki/uc-union/union-ads-sdk-unity-demo/res/ub.png)


[banner-demo]: https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs#L39
[demo-project-link]: https://github.com/uc-union/union-ads-sdk-unity-demo
