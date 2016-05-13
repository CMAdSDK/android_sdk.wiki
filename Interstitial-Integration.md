# Interstitial Integration for Android

Sample code:

		//init InterstitialAdManager
		//parameter：Context , posid
		InterstitialAdManager interstitialAdManager＝new InterstitialAdManager(Context, posid)
		//set this callback interface if you need callback。
		interstitialAdManager.setInterstitialCallBack(new InterstitialAdCallBack() {
					@Override
					public void onAdLoadFailed(int errorCode) {
						//request failed								
					}
					@Override
					public void onAdLoaded() {
						／／request success
					}

					@Override
					public void onAdClicked() {
						//ad clicked	
					}

					@Override
					public void onAdDisplayed() {
							//ad display
					}

					@Override
					public void onAdDismissed() {
						//click close button that ad destory
					}
				});
    ```
	start load InterstitialAd 

	```
	interstitialAdManager.loadAd();
	```
	display InterstitialAd 



