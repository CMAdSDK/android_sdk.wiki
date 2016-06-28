# The main APIs for the Vast Ad
* **com.cmcm.picks.VastAd**

	Methodology | Method Description
	------- | -------
        VastAd(Context context, String posId) | create an instance of VastAd,parameters:Context and posid.
	load() | ad downloading
	setListener(VastVideoListener vastVideoListener) | set callback interface vastVideoListener.
	createVastView(VastVideoProgressListener vastVideoProgressListener) | create a instance of VastView to be showed,parameter is the interface vastVideoProgressListener.

* **com.cmcm.picks.internal.vastvideo.VastView**

	Methodology | Method Description
	------- | -------
        show() | show the vast ad and play the video.
	onResume() | the lifecycle method of VastView(as a view).
        onPause() | the lifecycle method of VastView(as a view).
        onDestroy() | the lifecycle method of VastView(as a view).
	
* **com.cmcm.adsdk.interstitial.InterstitialAdCallBack**

	Methodology | Method Description
	--------------- |   -----------------
		onAdLoaded( )	 | ad request implement                      
	onAdLoadFailed( ) | ad request failure
	onAdClicked( ) | ad click
	onAdDisplayed( ) | ad display
	onAdDismissed(int errorcode)	 | click ‘close’ button to close ad unit



