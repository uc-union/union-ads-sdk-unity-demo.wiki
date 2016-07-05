### API说明 
 
***

## API相关接口类及参数说明
### AdSDK

AdSDK是广告SDK的初始化控制类，主要用于对SDK的初始化。

主要接口及参数说明：
```c#
public static void start()
```

**使用**：广告SDK的初始化函数，必须在其他广告API调用之前被调用，推荐在程序初始化的时候被调用。    

### AdRequest
AdRequest标识一个广告请求，可以通过`AdRequest::Builder`设置广告请求的参数并构建广告请求。
`AdRequest.Builder`主要接口及参数说明：
```c#
public static AdRequest build()
```
**使用**：构建AdRequest对象。   
**返回值**：返回一个全新构建的AdRequest对象。   

```c#
public Builder pub(String pub)
```
**使用**：设置广告请求的pub.   
**参数**：   
`pub`： 广告请求的pub。   
**返回值**：AdRequest::Builder实例对象。    


```c#
public Builder testDeviceId(string testDeviceId)
```
**使用**：设置测试用的deviceId.   
**参数**：   
`testDeviceId`： 通常是第三方广告SDK（facebook等）的测试请求参数，一般SDK会从Logcat输出相关testDeviceId的提示信息。   
**返回值**：AdRequest::Builder实例对象。   

```c#
public Builder withParams(Params param)
```
**使用**：设置广告请求的附加请求参数。该参数由额外的Param builder构建，比如`NativeAdRequestParamBuilder`.   
**参数**：   
`param`： 要请求的广告所需的附加参数。   
**返回值**：`AdRequest::Builder`实例对象。   
### Ad
标识一个广告，可以通过一个AdRequest加载广告内容。虽然在使用中我们会使用它的子类Banner(条幅广告), Interstitial(插屏广告）, NativeAd（原生广告）， 但对外可见的接口只是Ad中的接口，所以这里只介绍Ad中的接口。

主要接口及参数说明：
```c#
void setListener(AdListener adListener)
```
**使用**：设置广告事件监听器，用来监听广告加载的状态，广告是否被点击或打开等。   
**参数**：    
`adListener`： 广告加载监听器。    

```c#
void load(AdRequest adRequest)
```
**使用**：开始加载广告。    
**参数**：    
`adRequest`： 广告请求对象，包含着广告请求的参数    

```c#
void stopLoading()
```
**使用**：停止广告加载。   

```c#
void show()
```
**使用**：显示广告，一般需要在广告加载成功之后调用。    

### AdListener
广告事件监听器，监听广告加载的过程和结果，比如广告加载是否成功，广告是否被点击等。

主要接口及参数说明：
```c#
void onLoaded(Ad ad)
```
**使用**：广告被成功加载。   
**参数**：    
`ad`： 被成功加载的广告对象。    

```c#
void onClosed(Ad ad)
```
**使用**：广告被关闭。   
**参数**：    
`ad`： 被关闭的广告。     

```c#
void onOpened(Ad ad)
```
**使用**：广告被打开。   
**参数**：   
`ad`： 被打开的广告。    

```c#
void onClicked(Ad ad)
```
**使用**：广告被点击。   
**参数**：    
`ad`： 被点击的广告。    

```c#
void onError(Ad ad, AdError error)
```
**使用**：广告加载出错。    
**参数**：    
`ad`： 广告加载出错的广告    
`error`： 广告出错信息     
### AdError
广告出错的错误信息。包括错误码和详细的错误信息。
主要错误码如下：

|错误码|对应值|含义|
|---|---|---|
|ERROR_CODE_NETWORK_ERROR|1000|网络错误|
|ERROR_CODE_NO_FILL|1001|没有匹配的广告|
|ERROR_CODE_INTERNAL_ERROR|1002|内部错误|
|ERROR_CODE_SERVER_ERROR|1003|服务器错误|
|ERROR_CODE_REMOTE_CLOSED|1004|远端被关闭|
### Banner
条幅广告。
主要接口及参数说明（其他接口见.3)：
```c#
public void setShowRect(Rect rect)
```
**使用**：设置banner的显示区域，   
**参数**：    
`rect`： banner的显示区域，坐标以像素为单位。     

```c#
void show()
```
**使用**：显示广告，在广告加载成功之后调用。    

### InterstitialAd
插屏广告。

主要接口及参数说明（其他接口见.3)：
```c#
void show()
```
**使用**：显示广告，在广告加载成功之后调用。    

### NativeAd
原生广告。原生广告成功获取之后会返回给用户，主要包括四个部分：标题，广告详细描述，图标地址和封面大图地址。用户在广告成功加载之后可以通过以下接口获取相关信息。

主要接口及参数说明：（其他接口见.3)：
```c#
public string getTitle()
```
**使用**：获取原生广告的标题。      
**返回值**：原生广告的标题。      

```c#
public string getDescription()
```
**使用**：获取原生广告的广告详细描述信息。     
**返回值**：原生广告的广告详细描述信息。      

```c#
public string getIconUrl()
```
**使用**：获取原生广告图标地址。      
**返回值**：原生广告图标地址。      

```c#
public string getCoverUrl()
```
**使用**：获取原生广告的封面大图地址。     
**返回值**：原生广告的封面大图地址。     

### NativeAdRequestBuilder
Native广告请求参数Builder，用于组装Native广告请求除了通用参数（pub, testDeviceId)之外的参数,通过AdRequestOption::newNativeBuilder构建。

主要接口及参数说明：

```c#
public NativeAdRequestParamBuilder requestExtraResource(bool switcher)
```
**使用**：只用于原生广告， 设置是否需要请求大图资源，对于自定义的广告位，如果小图标和文字足够，则没有必要浪费资源去请求大图资源，则可设置此标志位为false, 默认为true.    
**参数**：    
`switcher`:是否请求大图资源。

```c#
public NativeAdRequestParamBuilder requestCoverImageSize(int width, int height)
```
**使用**：只用设置请求封面大图的最佳尺寸。    
**参数**：    
`width`:宽度,像素为单位。    
`height`:高度,像素为单位。    

