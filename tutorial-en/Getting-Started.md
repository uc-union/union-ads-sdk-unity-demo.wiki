## Set up the SDK

*** 

## Download related materials for SDK and Demo
All related materials for all published versions of Union Ads Unity SDK are stored in [Released versions](https://github.com/uc-union/union-ads-sdk-unity-demo/releases "release page"), please download the latest version.     
AdSDKUnityPlugin.unitypackage includes related materials for SDK and Demo.   

## Import materials and project configuration

Currently, Union Ad SDK supports three ad networks, Facebook, Google and Union. Developers can choose to integrate with one or more of them. 

When importing materials, developers can choose not to import some libraries based on their own needs. Unselect relevant materials when importing, if you don't need to integrate with a certain ad network. 

### Union Ad Integration
  
Select unionads-x.x.x.jar when importing. 
    
### Google Ad Integration
   
Select all aar files beginning with play-services when importing.    
      
### Facebook Ad Integration    
 
1. Select audiencenetwork-xxx.jar when importing.          
2. Add the following sub-tags to the Application tag. 
```xml
<activity
  android:name="com.facebook.ads.InterstitialAdActivity"
  android:configChanges="keyboardHidden|orientation|screenSize" />
```
