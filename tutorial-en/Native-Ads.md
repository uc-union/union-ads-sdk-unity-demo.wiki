## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Native ads are the type of ads Ad SDK can offer, where developers enjoy the greatest flexibility. Ad SDK only returns the relevant sources of the ads to the developer, and developer himself would decide the placement, size and layout of the ads.

Example codes are listed below, for a complete example please refer to **[native-demo][native-demo]**

```cs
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
        List<Image> images = mAd.getCovers();
        //...show content or load image
 
    }
    public virtual void onOpened(Ad ad) { }
}

NativeAd nativeAd = new NativeAd();
nativeAd.setListener(new SampleAdListener(nativeAd));
AdRequest adRequest = new AdRequest.Builder()//
    .pub("ssr@debugnative")//
    .build();
nativeAd.load(adRequest);
```


> NOTE: **ssr@debugnative** is a test id, **be sure that use the one which developer applied for in product code**.

### Image Filter

Developer can get all the cover images by `getCovers()` method in `NativeAd` instance by default. And developer should pick up a appropriate one according to demands.

The SDK provide a helper method `getFilteredCover` to help developer to simplify filtering images by passing the expected width & height (dp).

```cs
public CoverImage getFilteredCover(int width, int height)
```

> `ImageFiler` may return `null` if can not find a matched image approached to expected width & height.

## DEMO

Once you run the [demo project][demo-project-link] and show the native ad, you should see something like this:

![native-ads-example](https://raw.githubusercontent.com/wiki/uc-union/union-ads-sdk-unity-demo/res/un.png)


[native-demo]: https://github.com/uc-union/union-ads-sdk-unity-demo/blob/master/Assets/Mediation-SDK/Demo/Demo.cs#L100
[demo-project-link]: https://github.com/uc-union/union-ads-sdk-unity-demo
