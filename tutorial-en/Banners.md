## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Banner ad is displayed in the form of rectange image. Developers can set its placement and size with great flexibility.

Example codes are listed below, for a complete example please refer to **[Banner Demo][banner-demo]**

```cs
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
banner.setShowPos(0,0);
banner.setListener(new SampleAdListener(banner) );
AdRequest adRequest= new AdRequest.Builder()//
    .pub("ssr@debugbanner")//
    .build();
banner.load(adRequest);
```

> NOTE:
> 1. Call Banner.show() when loaded, or the banner will not show.
> 2. **ssr@debugbanner** is a test id, **be sure that use the one which developer applied for in product code**.
> 3. The demo code shows how to display a banner ad at the top of an UI page, if you need to display a banner at bottom of
your UI page, see the [Bottom Banner Demo Code](https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs#L68). The default banner size is 320X50, and you should take dpi factor into consideration.

## DEMO

Once you run the [demo project][demo-project-link] and show the banner ad, you should see something like this:

![banner-example](https://raw.githubusercontent.com/wiki/uc-union/union-ads-sdk-unity-demo/res/ub.png)


[banner-demo]: https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs#L54
[demo-project-link]: https://github.com/uc-union/union-ads-sdk-unity-demo
