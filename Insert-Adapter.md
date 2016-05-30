# Insert Adapter for PEGASI SDK

Pegasus is interspersed sdk provide another access to other advertisers' ad the way , this way developers can facebook, admob, mopub, yahoo advertiser in any one or all of them.

#Resource File And Insert Adapter

**obtain Resource File and Insert Adapter:**

Resource File sdk and Insert Adapter, check out [the Insert Adapter](https://github.com/CMAdSDK/android_sdk/tree/master/Insert_adapter).


###1.Need access to download ads.
###2.New projects in the specified directory 
     com.cmcm.adsdk.adapter；

###3.The download directory xxxAdapter.java classes into the directory specified under 2


###4.The download directory sdk is placed under the libs directory and file referenced in gradle
	
	 facebook、mopub、yahoo：
	 worldCompile fileTree(dir: 'libs/xxxxx', include: '*.jar')
	 admob：
	 repositories {
   			flatDir {
        		dirs 'libs'
    		}
		}
	worldCompile(name: 'play-services-analytics-7.8.0', ext: 'aar')
    worldCompile(name: 'play-services-base-7.8.0', ext: 'aar')
    worldCompile(name: 'play-services-ads-7.8.0', ext: 'aar')

###5.Add interspersed add Adapter

 	CMAdManager.applicationInit(this, "", "") Add the following code ; 
	//mopub Interspersed with ads
 	CMAdManager.getFactory().addLoaderClass("mp", "com.cmcm.adsdk.adapter.MopubNativeAdapter");
	//facebook Interspersed with ads	
    CMAdManager.getFactory().addLoaderClass("fb", "com.cmcm.adsdk.adapter.FacebookNativeAdapter");
 	//admob Interspersed with ads
	CMAdManager.getFactory().addLoaderClass("ad", "com.cmcm.adsdk.adapter.AdmobNativeAdapter");
 	//yahoo Interspersed with ads
    CMAdManager.getFactory().addLoaderClass("yh", "com.cmcm.adsdk.adapter.YahooNativeAdapter");


###4.Adding confusion script

	 //mopub Advertising confusion 	 
	 -keep class com.cmcm.adsdk.adapter.MopubNativeAdapter{ *; }
 	 //facebook Advertising confusion 	  	
	 -keep class com.cmcm.adsdk.adapter.FacebookNativeAdapter{ *; }
 	 //admob Advertising confusion 	      
	 -keep class com.cmcm.adsdk.adapter.AdmobNativeAdapter{ *; }
	 //yahoo Advertising confusion 	 
     -keep class com.cmcm.adsdk.adapter.YahooNativeAdapter{ *; }

