# Interstitial Integration for Android

获取Interstitial样式广告步骤：

		1：创建InterstitialAdManager对象；
        2：load and show interstitial Ad；


1：创建InterstitialAdManager对象；
			
		if(interstitialAdManager == null) {
			interstitialAdManager = new InterstitialAdManager(this, posid);
		}

2：load and show interstitial ad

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
   
	interstitialAdManager.loadAd();
	



