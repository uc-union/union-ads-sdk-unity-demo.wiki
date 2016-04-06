### Facebook聚合指南

***

## 介绍

详见[Facebook官网](https://developers.facebook.com/docs/audience-network)

## 接入指南

### Android Studio (强烈推荐)

在`build.gradle`中加入`repositories`信息

```gradle
repositories {
    mavenCentral()
}
```

> 注意：对于中国境内的开发者，如果连接官方maven的速度较慢，可以考虑使用国内的镜像资源，如 [开源中国Maven库](http://maven.oschina.net/help.html)

添加`dependencies`依赖

```gradle
dependencies {
    'com.facebook.android:audience-network-sdk:4.+'
}
```

### Eclipse

需要从Facebook官网的[下载页面](https://developers.facebook.com/docs/android/downloads#direct-downloads)下载对应的SDK

> 注意：新版的Facebook SDK均采用aar格式

把`AudienceNetwork.aar`在本地解压，得到如下目录结构

```
AudienceNetwork.aar
    |--(目录)
    |--AndroidManifest.xml
    |--proguard.txt
    |--classes.jar
```

并按照下述步骤操作:

1. 将`classes.jar`改名并放到`libs`目录中
2. 将`AndroidManifest.xml`的内容合并到应用开发者自己工程的`AndroidManifest.xml`中
3. 将`proguard.txt`的内容合并到应用开发者自己工程的`proguard.pro`中
4. 如需接入插屏广告，还需在`AndroidManifest.xml`中添加下述内容
```xml
<application android:label="@string/app_name">
    ...
    <activity android:name="com.facebook.ads.InterstitialAdActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
</application>
```
