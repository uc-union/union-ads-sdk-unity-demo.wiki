### API Introduction 
 
***

## Relevant Interfaces & Parameters for API
### AdSDK

AdSdk is the initialization control class of ad SDK, which is mainly used for the initialization of SDK.

Main interface and parameter description
```c#
public static void start()
```

**Instruction**：The initialization function of the ad SDK must be called before other ad API calls, and it is recommended to be called when the program is initialized.    

### AdRequest
AdRequest identifies an ad request，which can use AdReques::Builder to set the parameter of the AdRequest and build the ad request.
Main interface and parameter description：
```c#
public static AdRequest build()
```
**Instruction**：Build AdRequest Object.   
**Returned value**：Will return a newly constructed AdRequest object.   

```c#
public Builder pub(String pub)
```
**Instruction**：Set the pub for ad request 
**Parameter**：   
`pub`： Pub use for ad request. 
**Returned value**：AdRequest::Builder object    


```c#
public Builder testDeviceId(string testDeviceId)
```
**Instruction**：Set deviceId for test .  
**Parameter**：   
`testDeviceId`： deviceId for the test   
**Returned value**：AdRequest::Builder object    

```c#
public Builder withParams(Params param)
```
**Instruction**：Set the Ad request additional request parameters. This parameter is built by an extra Param builder, such as NativeAdRequestParamBuilder    
**Parameter**：   
`param`： Additional parameters   
**Returned value**：`AdRequest::Builder`object   
### Ad
To identify an ad, you can load ad content via AdRequest. We usually use its sub-category, AdView (Banner), InterstitialAdial, NativeAd. 

Main interface and parameter description:
```c#
void setListener(AdListener adListener)
```
**Instruction**：Set ad event listener to listen in to the ad loading status, whether ads are clicked or opened.
**Parameter**：    
`adListener`： Ad loading listener  

```c#
void load(AdRequest adRequest)
```
**Instruction**：Start to load ad    
**Parameter**：    
`adRequest`： Ad request object, including ad request parameters 

```c#
void stopLoading()
```
**Instruction**：Stop ad loading   

```c#
void show()
```
**Instruction**：Show ads, need to use after ad is successfully loaded.   

### AdListener
Advertising event listener, to monitor the process and result of the loading advertisement, such as if the ads have been clicked or opened. 

Main interface and parameter description:
```c#
void onLoaded(Ad ad)
```
**Instruction**：Ad loaded successfully.  
**Parameter**：    
`ad`： Ad object loaded successfully.

```c#
void onClosed(Ad ad)
```
**Instruction**：Ad has been turned off   
**Parameter**：    
`ad`：Ad objects which has been turned off   

```c#
void onOpened(Ad ad)
```
**Instruction**：Advertising is opened
**Parameter**：   
`ad`： Advertising is opened   

```c#
void onClicked(Ad ad)
```
**Instruction**：Advertising is clicked.  
**Parameter**：    
`ad`： Advertising is clicked.

```c#
void onError(Ad ad, AdError error)
```
**Instruction**：Advertising loading errors.    
**Parameter**：    
`ad`： Advertising loading errors.   
`error`： Advertising error message   
### AdError
Advertising error messages includes error code and detailed error information. 
Main error code are as follows：

|Error Code |Corresponding|Meaning|
|---|---|---|
|ERROR_CODE_NETWORK_ERROR|1000|Network errors|
|ERROR_CODE_NO_FILL|1001|There is no matching ads|
|ERROR_CODE_INTERNAL_ERROR|1002|Internal Error|
|ERROR_CODE_SERVER_ERROR|1003|Server Error|
|ERROR_CODE_REMOTE_CLOSED|1004|The remote is closed|
### Banner
Banner Ads

Main interface and parameter description:（Other interfaces are in 5.2.3)：
```c#
public void setShowRect(Rect rect)
```
**Instruction**：Set the display area of the banner   
**Parameter**：    
`rect`： Banner display area, coordinates in pixels.    

```c#
void show()
```
**Instruction**：Display ads, use after the ad is successfully loaded.     

### InterstitialAd
Interstitial Ads

Main interface and parameter description:(Other interfaces are in 5.2.3):
```c#
void show()
```
**Instruction**：Display ads, use after the ad is successfully loaded.     

### NativeAd
Native advertisements. Native advertising when successfully required, will be returned to the developers, mainly
Includes four parts: Title, Detail description, Ad icon URL and cover picture URL. After the advertisement has been successfully loaded, developers can get the relevant information through the following interfaces:

 
Main interface and parameter description:
(Other interfaces are in 5.2.3):
```c#
public string getTitle()
```
**Instruction**：Get the title of the Native ads   
**Returned value**：Return the title of the Native ads     

```c#
public string getDescription()
```
**Instruction**：Get the detailed description of the Native ads   
**Returned value**：Returned the detailed description of the Native ads     

```c#
public string getIconUrl()
```
**Instruction**：Get Icon URL of the Native ads     
**Returned value**：Returned Icon URL of the Native ads     

```c#
public string getCoverUrl()
```
**Instruction**：Get Cover URL of the Native ads      
**Returned value**：Returned Icon URL of the Native ads   

### NativeAdRequestBuilder
Native ads request parameter Builder is used to assemble Native ads parameters, exclude commom parameter (pub, testDeviceId), which is built through AdRequestOption::newNativeBuilder.

Main interface and parameter description:

```c#
public NativeAdRequestParamBuilder requestExtraResource(bool switcher)
```
**Instruction**：Only use for Native ads when large pic resources are needed. If the little icon and text are enough, there is no need to request for large pic resources, and the zone bit can be set as “false”, default as true.    
**Parameter**：    
`switcher`:Whether to request the large image resources

```c#
public NativeAdRequestParamBuilder requestCoverImageSize(int width, int height)
```
**Instruction**：Only use for the best size of the cover picture.    
**Parameter**：    
`width`:Width, Pixels    
`height`:Height, Pixels    

