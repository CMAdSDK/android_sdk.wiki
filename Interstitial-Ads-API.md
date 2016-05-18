- **com.cmcm.adsdk.interstitial.InterstitialAdManager**
<table>
<tbody>
<tr><td>**Methodology**</td><td>**Method Description**</td></tr>
<tr><td>loadAd()</td><td>ad downloading</td></tr>
<tr><td>showAd()</td><td>ad display</td></tr>
<tr><td>setInterstitialCallBack(InterstitialAdCallBack listener)</td><td>set callback interface </td></tr>
<tr><td>setInterstialOverClickEnable(boolean enable)</td><td>set whether the shaded are response or not when cliked (no response in default)</td></tr>
</tbody>
</table>
- **com.cmcm.adsdk.interstitial.InterstitialAdCallBack**
<table>
<tbody>
<tr><td>**Methodology**</td><td>**Method Description**</td></tr>
<tr><td>onAdLoaded( )</td><td>ad request implement</td></tr>
<tr><td>onAdLoadFailed( )</td><td>ad request failure</td></tr>
<tr><td>onAdClicked( )</td><td>ad click</td></tr>
<tr><td>onAdDisplayed( )</td><td>ad display</td></tr>
<tr><td>onAdDismissed(int errorcode)</td><td>click ‘close’ button to close ad unit</td></tr>
</tbody>
</table>
