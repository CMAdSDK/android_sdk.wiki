# Vast Ads Integration for Android
Vast ads let you easily monetize your app in a way that’s consistent with its existing design.You can display a video in you App,which can attract consumers.
# Prerequisites
Before integrating vast ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/CMAdSDK/android_sdk/wiki/Getting-Started) to integrate the SDK into your project.
#Sample code And obtain vast Ads Steps

**obtain sample code:**

For a complete example, check out [the CMAdSDK-sample](https://github.com/CMAdSDK/android_sdk).

**obtain Vast Ads Steps:**

1.Create VastAd and set  VastVideoListener

2.Load Vast Ad

3.Create VastView  for display.

4.Add the VastView to the your view container and display vast Ad 

**Notes:**The life cycle of the VastView should be along with the activity,
      when the activity call the onResume(),onPause() and onDestory(),
	  the VastView should call the same method.For more details,please reference the sampleDemo.

#Load vast ads in your app
###Check your AndroidManifest.xml file
Be sure you have the following permissions:

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.WAKE_LOCK"/>
<uses-permission android:name="android.permission.DISABLE_KEYGUARD"/>
```

###1.Create VastAd and set  VastVideoListener 

		
```java
        //setp1 : create a instance of VastAd
        //The first parameter：Context
        //The second parameter: posid
        vastAd = new VastAd(this, mAdPosid);

        //set callback listener(VastVideoListener)
        vastAd.setListener(new VastAd.VastVideoListener(){
            @Override
            public void onLoadSuccess() {
                clean();
                Toast.makeText(VastSampleActivity.this, "vastAd onLoadSuccess", Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onLoadError(int errorCode) {
                viewSetEnabled(true);
                Toast.makeText(VastSampleActivity.this, "load error,errorCode =" + errorCode, Toast.LENGTH_SHORT).show();
            }
        });
	
```
###2.Load Vast Ad

		
```java
        //step2 : start load  Vast Ad
        vastAd.load();
	
```
###3.Create VastView  for display.

```java
	    //step3: create VastView
         mVastView = vastAd.createVastView(new  VastVideoProgressListener {

        @Override
        public void onVastVideoShow() {
            Log.i(VastSampleActivity.class.getSimpleName(), "onVastVideoShow");
        }

        @Override
        public void onVastVideoShowFail(String errorInfo) {
            Log.i(VastSampleActivity.class.getSimpleName(), "onVastVideoShowFail:" + errorInfo);
        }

        @Override
        public void onVastVideoComplete() {
            Log.i(VastSampleActivity.class.getSimpleName(), "onVastVideoComplete");
        }
        @Override
        public void onVastVideoClick() {
            Log.i(VastSampleActivity.class.getSimpleName(), "onVastVideoClick");
        }});
```
###4.Add the VastView to the your view container and display vast Ad 	

```java
        // remove old ad view
		vast_parent.removeAllViews();
		// add the VastView
        vast_parent.addView(mVastView);
        mVastView.show();
```

See VastSampleActivity.java from CMAdSDK-sample for a full example.

