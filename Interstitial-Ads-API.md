# Interstitail Ad API
The SDK Base Version APIs are the same as the SDK Ext Version APIs.
* **com.cmcm.adsdk.interstitial.InterstitialAdManager**

	Methodology | Method Description
	------- | -------
	loadAd() | ad downloading
	showAd() | ad display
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



