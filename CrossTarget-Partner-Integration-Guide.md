## Service Flow
```
+---------------+     +----------------+     +----------+
| Crosstarget   +---> |  Advertiser    +---> | Tracking |
| Partner Url   |     |  EndPoint Url  |     | Service  |
+-----+---------+     +-+---+----------+     +-----+----+
      ^                 |   ^                      |
      |                 |   |                      |
      +-----------------+   +----------------------+
      Postback Event Send      Postback Event Send
```

## Integration Process
1. Define receiving Tracking and Postback according to CrossTarget’s guide. 
2. Register Publisher’s information and Publisher’s Postback settings under CrossTarget’s System  
3. CrossTarget will issue crosstarget_tracking_url per publisher for each campaign. 
4. Add necessary Parameters to given crosstarget_tracking_url before starting the campaign.
5. Test if publisher is receiving install postback correctly by downloading with publisher’s final URL.

## Advertiser EndPoint URL
URL from advertiser which CrossTarget uses to re-direct to final page.


## Crosstarget Tracking URL
#### Restriction
  - One can only use agreed parameters. If additional parameter is needed,  both sides need to meet agreement before adding new parameter. 
  - “click_id” is a must when receiving postback. If one does not have Unique Transaction ID then he/she can insert fixed value. 
  - Detailed Statistics are only possible through “aff_source” values. If multiple values needs to be combined than please make into one value such as {id}_{app}. 
  - All parameters need URL Encode. If symbols such as #and& are used, it might not direct to installation page correct. 
  - Please deliver correct “google_aid” and “ios_ifa” as they are used to measure performance. If it is impossible to deliver, than please leave it empty.

#### Parameter Guide
* `google_aid` (Recommend) Android Google AID
* `ios_ifa` (Recommend) iOS IDFA
* `click_id` <u>**(Required)**</u> Partner’s  Unique transaction id
* `aff_source` (Recommend) : Partner’s source information (able to analyze performance by each source)
* `aff_sub_source` Sub-source which Partner uses 
* `aff_id` Partner’s Campaign Info
* `aff_app_id` Partner’s Application information
* `aff_sub` Extra parameter field 
* `aff_sub2` Extra parameter field 
* `aff_sub3` Extra parameter field 
* `aff_sub4` Extra parameter field 
* `aff_sub5` Extra parameter field 

#### Result 
One can check for error by calling URL with HTTP code
- 302 : Operating correctly ; Directed to Installation page
- 401 : Certification code is not correct; please send current URL to account manager
- 204 : The campaign is either paused or does not exist.
- 404 : This address is not valid; please check with account manager 

#### Example
> `http://crosstarget_tracking_url`?click_id=&aff_source=&aff_sub_source=&aff_id=&aff_app_id=&google_aid=&ios_ifa=&aff_sub=&aff_sub2=&aff_sub3=&aff_sub4=&aff_sub5=

## Sending Postback 
#### Restrictions
  - If tracking tool does not deliver the value, the parameter can be delivered empty 
  - All the values are delivered in UTF-8, URLEncode
  - Only “install” postback is available
  - Postback is sent within 5 minute in Batch. One can receive multiple postbacks at once. 
  - If publisher cannot receive postback due to publisher’s problem, we do not re-send the postback. If one wants to compare the performance, please contact your account manager. 

#### Guide
This is a list of parameters that we can send upon Partner’s request (only for installs). Some of the parameters might not be delivered due to advertiser’s or tracking tool’s restriction. Please negotiate before setting parameters.

* `{crosstarget_click_id}` Crosstarget Unique Id (ex. 57e8dbdcd7143441c18b4c73)
* `{crosstarget_ads_idx}` Crosstarget CampaignAds Id (ex. 123)
* `{aff_click_id}` delivered by Partner’s URL `click_id`
* `{aff_source}` delivered by Partner’s URL `aff_source`
* `{aff_sub_source}` delivered by Partner’s URL `aff_sub_source`
* `{aff_id}` delivered by Partner’s URL `aff_id`
* `{aff_app_id}` delivered by Partner’s URL `aff_app_id`
* `{aff_sub}` delivered by Partner’s URL `aff_sub`
* `{aff_sub2}` delivered by Partner’s URL `aff_sub2`
* `{aff_sub3}` delivered by Partner’s URL `aff_sub3`
* `{aff_sub4}` delivered by Partner’s URL `aff_sub4`
* `{aff_sub5}` delivered by Partner’s URL `aff_sub5`
* `{event}` Event Name (install, open, etc..)
* `{platform}` Device Platform (android or ios)
* `{device_model}` Device ModelName
* `{device_ip}` Device Ipv4 (0.0.0.0)
* `{datetime_utc}` Convertion DateTime UTC (ex. 2016-09-26 00:00:00)
* `{datetime_kst}` Convertion DateTime KST (ex. 2016-09-26 09:00:00)
* `{google_aid}` Android Google AID
* `{ios_ifa}` iOS IDFA
* `{android_id}` Android ID
* `{aid_or_ifa}` Either  Android Google AID or iOS IDFA
* `{trk_name}` Advertiser’s Tracking Tool Name 

#### Example
> `http://postback_url`?click_id={aff_click_id}&event={event}&ios_ifa={ios_ifa}&google_aid={google_aid}&d_model={device_model}&d_os={platform}&d_ip={device_ip}&sub1={aff_sub}&sub2={aff_sub2}&sub3={aff_sub3}&sub4={aff_sub4}&sub5={aff_sub5}&convertion_time={datetime_kst}
