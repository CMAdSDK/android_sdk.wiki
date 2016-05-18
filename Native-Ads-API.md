####SDK Base Version API
The API for SDK Base Version :
- com.cmcm.adsdk.nativead.NativeAdManagerMini
<br/>
<table>
<tbody>
<tr><td>**Methodology**</td><td>**Method Introduction**</td></tr>
<tr><td>NativeAdManagerMini(Context context, String posid)</td><td>NativaAdManagerMini construct function</td></tr>
<tr><td>setNativeAdListener(INativeAdLoaderListener listener)</td><td>set callback interface</td></tr>
<tr><td>loadAd( )</td><td>concurrent load ads</td></tr>
<tr><td>preloadAd( )</td><td>sequence load ads</td></tr>
<tr><td>getAd( )</td><td>get ads</td></tr>
</tbody>
</table>
- com.cmcm.baseapi.ads.INativeAd
<table>
<tbody>
<tr><td>**Methodology**</td><td>**Method Introduction**</td></tr>
<tr><td>getAdtitle()</td><td>ad title</td></tr>
<tr><td>getAdBody()</td><td>ad description</td></tr>
<tr><td>getAdIconUrl()</td><td>ad icon url</td></tr>
<tr><td>getAdCoverImageUrl()</td><td>ad background picture Url</td></tr>
<tr><td>getAdCallToAction()</td><td>ad button text</td></tr>
<tr><td>getAdStarRating()</td><td>ad star score（can be null）</td></tr>
<tr><td>getAdSocialContext()</td><td>ad download amount or website（can be null）</td></tr>
<tr><td>hasExpired()</td><td> check ad expired（true mean expired）</td></tr>
<tr><td>isDownLoadApp()</td><td>check download type app (true: yes false: no null: no information</td></tr>
<tr><td>setImpressionListener(ImpressionListener listener)</td><td>set callback after SDK ad impression report </td></tr>
<tr><td>registerViewForInteraction(View view)</td><td>bundle ad view with ad itself(requested) </td></tr>
<tr><td>unregisterView()</td><td>unbundling ad view with ad itself(requested)</td></tr>
</tbody>
</table>


####SDK Ext Version API
The API for SDK Ext Version :
- com.cmcm.adsdk.nativead.NativeAdManagerEx
<table>
<tbody>
<tr><td>**Methodology**</td><td>**Method Introduction**</td></tr>
<tr><td>NativeAdManagerEx(Context context, String posid)</td><td>NativaAdManagerEx construct function</td></tr>
<tr><td>setNativeAdListener(INativeAdLoaderListener listener)</td><td>set callback interface</td></tr>
<tr><td>loadAd( )</td><td>concurrent load ads</td></tr>
<tr><td>preloadAd( )</td><td>sequence load ads</td></tr>
<tr><td>getAd( )</td><td>get ads</td></tr>
</tbody>
</table>
- com.cmcm.baseapi.ads.INativeAd
<table>
<tbody>
<tr><td>**Methodology**</td><td>**Method Introduction**</td></tr>
<tr><td>getAdtitle()</td><td>ad title</td></tr>
<tr><td>getAdBody()</td><td>ad description</td></tr>
<tr><td>getAdIconUrl()</td><td>ad icon url</td></tr>
<tr><td>getAdCoverImageUrl()</td><td>ad background picture Url</td></tr>
<tr><td>getAdCallToAction()</td><td>ad button text</td></tr>
<tr><td>getAdStarRating()</td><td>ad star score（can be null）</td></tr>
<tr><td>getAdSocialContext()</td><td>ad download amount or website（can be null）</td></tr>
<tr><td>hasExpired()</td><td> check ad expired（true mean expired）</td></tr>
<tr><td>isDownLoadApp()</td><td>check download type app (true: yes false: no null: no information</td></tr>
<tr><td>setImpressionListener(ImpressionListener listener)</td><td>set callback after SDK ad impression report </td></tr>
<tr><td>registerViewForInteraction(View view)</td><td>bundle ad view with ad itself(requested) </td></tr>
<tr><td>unregisterView()</td><td>unbundling ad view with ad itself(requested)</td></tr>
</tbody>
</table>
