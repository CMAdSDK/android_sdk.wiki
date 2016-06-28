# The main APIs for the Vast Ad
* **com.cmcm.picks.VastAd**

	Methodology | Method Description
	------- | -------
        VastAd(Context context, String posId) | create an instance of VastAd,parameters:Context and posid.
	load() | ad downloading
	setListener(VastAd.VastVideoListener vastVideoListener) | set callback interface vastVideoListener.
	createVastView(VastVideoProgressListener vastVideoProgressListener) | create a instance of VastView to be showed,parameter is the interface vastVideoProgressListener.

* **com.cmcm.picks.internal.vastvideo.VastView**

	Methodology | Method Description
	------- | -------
        show() | show the vast ad and play the video.
	onResume() | the lifecycle method of VastView(as a view).
        onPause() | the lifecycle method of VastView(as a view).
        onDestroy() | the lifecycle method of VastView(as a view).
	
* **com.cmcm.picks.internal.vastvideo.VastVideoProgressListener**

	Methodology | Method Description
	--------------- |   -----------------
	onLoadSuccess()	 | ad loaded successfully                       
	onLoadError(int errorCode) | ad request failure

* **com.cmcm.picks.VastAd.vastVideoListener**

	Methodology | Method Description
	--------------- |   -----------------
	onVastVideoShow() | the vast ad begin to display.
	onVastVideoShowFail(String errorInfo) | the vast ad showed failure
        onVastVideoComplete() | the vast ad display completed.
        onVastVideoClick() | click the vast ad fot details. 


