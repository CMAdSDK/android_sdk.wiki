# The main APIs for the Vast Ad
* **com.cmcm.picks.VastAd**

	Methodology | Method Description
	------- | -------
        VastAd(Context context, String posId) | create an instance of VastAd,parameters:Context and posid.
	loadAd() | ad downloading
	showAd() | ad display（Please make sure that the loadAd() is called and return success before use showAd() ）
	setInterstitialCallBack(InterstitialAdCallBack listener) | set callback interface
	setInterstialOverClickEnable(boolean enable) | set whether the shaded are response or not when cliked (no response in default)
	
* **com.cmcm.adsdk.interstitial.InterstitialAdCallBack**

	Methodology | Method Description
	--------------- |   -----------------
		onAdLoaded( )	 | ad request implement                      
	onAdLoadFailed( ) | ad request failure
	onAdClicked( ) | ad click
	onAdDisplayed( ) | ad display
	onAdDismissed(int errorcode)	 | click ‘close’ button to close ad unit



