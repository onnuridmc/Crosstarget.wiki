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

## 진행방법
1. Crosstarget 규격에 맞게 Tracking 및 Postback 수신 규격을 정의한다.
2. Crosstarget 시스템에 매체정보 등록 및 매체 Postback 수신 규격을 설정한다.
3. Crosstarget측에서 crosstarget_tracking_url 를 매체별로 발급하여 캠페인진행을 요청한다.
4. 발급된 crosstarget_tracking_url 에 필요한 Parameter를 추가하여 캠페인을 진행한다.
5. 매체사 최종 URL로 설치 후 `install` Postback이 매체사에 정상적으로 전달되는지 확인한다.

## Advertiser EndPoint URL
광고주가 발행한 URL로 크로스타겟에서 실제 리다이렉트되는 최종페이지 주소입니다.


## Crosstarget Tracking URL
#### URL 형식
* http://[도메인]/[버전]/click/[파트너명]/[인증키]/[캠페인번호]
* 예제) http://partners-api.a-link.co.kr/v4/click/crosstarget/1234567890abcdefghijklmnopqrstuvwxyz1234/12345

#### 제약사항
  - 사전정의된 Parameter만 사용가능하며, 별도 Parameter가 사용되야 할 경우 사전 협의가 필요합니다.
  - `click_id`는 포스트백을 수신하고자 할 경우 필수값입니다. Unique transaction id가 없을 경우 고정값을 넣어도 상관없습니다.
  - 상세집계는 `aff_source`로 전달된 값으로만 가능합니다. 만약, 여러값이 조합되어야 할경우 {id}_{app} 과 같이 하나값으로 조합해서 사용하시기 바랍니다.
  - 모든 Parameter는 URL Encode이 필요합니다. 만약 #,& 과 같은 특수문자가 그대로 사용될 경우 설치페이지까지 정상적으로 이동하지 못할 수 있습니다.
  - `google_aid` 나 `ios_ifa`는 성과측정시 사용되므로 잘못된 값이 전달되지 않도록 유의하시기 바랍니다. 만약, 추출이 불가능할 경우 값을 비워서 전달하시기 바랍니다.

#### 규격
* `google_aid` (Recommend) Android Google AID
* `ios_ifa` (Recommend) iOS IDFA
* `click_id` <u>**(포스트백 전달 시 필수값)**</u> 파트너사에서 사용하는 Unique transaction id. 
* `aff_source` (Recommend) 파트너사에서 사용하는 소스정보 (소스별 성과 분석 가능)
* `aff_sub_source` 파트너사에서 사용하는 서브소스 정보
* `aff_id` 파트너사의 캠페인 정보
* `aff_app_id` 파트너사의 어플리케이션 정보
* `aff_sub` 추가 파라미터 필드
* `aff_sub2` 추가 파라미터 필드
* `aff_sub3` 추가 파라미터 필드
* `aff_sub4` 추가 파라미터 필드
* `aff_sub5` 추가 파라미터 필드

#### 결과
해당 URL을 호출하면 HTTP CODE로 오류여부를 확인가능합니다.
- 302 : 정상적인 결과이며, 설치페이지로 바로 이동합니다.
- 401 : URL에 포함된 인증정보가 올바르지 않은 경우이며, 담당자에게 해당 URL을 전달해주시기 바랍니다.
- 204 : 존재하지 않거나 중지된 캠페인일 경우입니다.
- 404 : 실제 존재하지 않는 주소입니다. 담담자에게 해당 URL을 확인해주세요.

#### 예제
> `http://crosstarget_tracking_url`?click_id=&aff_source=&aff_sub_source=&aff_id=&aff_app_id=&google_aid=&ios_ifa=&aff_sub=&aff_sub2=&aff_sub3=&aff_sub4=&aff_sub5=

## Postback 전송
#### 제약사항
  - 트래킹서비스에서 전달받지 못한 경우 치환자명을 선언해도 공백으로 전달될 수 있습니다.
  - 모든값은 UTF-8로 URLEncode되어 전달됩니다.
  - 현재 `install` 이벤트에 대해서만 Postback전달이 가능합니다.
  - Postback전송은 5분이내에 전송되며, Batch형식으로 전달되다보니 동시에 여러건이 전달될 수 있습니다.
  - 매체사측 문제로 수신이 실패한 경우 에러처리하며, 현재 재처리는 하고 있지 않습니다. 수치를 비교해보고 싶다면, Crosstarget 대시보드를 참고하시기 바랍니다.

#### 규격
파트너사에 요청에 의해 Install 이벤트 발생시 파트너에 포스트백을 전달할 떄 사용가능한 값 리스트를 정의합니다. 일부값을 트래킹업체나 광고주 제약에 따라 전달이 불가능할수 있으니 사전협의를 거치기 바랍니다.

* `{crosstarget_click_id}` Crosstarget Unique Id (ex. 57e8dbdcd7143441c18b4c73)
* `{crosstarget_ads_idx}` Crosstarget CampaignAds Id (ex. 123)
* `{aff_click_id}` 파트너URL로 전달된 `click_id` 값
* `{aff_source}` 파트너URL로 전달된 `aff_source` 값
* `{aff_sub_source}` 파트너URL로 전달된 `aff_sub_source` 값
* `{aff_id}` 파트너URL로 전달된 `aff_id` 값
* `{aff_app_id}` 파트너URL로 전달된 `aff_app_id` 값
* `{aff_sub}` 파트너URL로 전달된 `aff_sub` 값
* `{aff_sub2}` 파트너URL로 전달된 `aff_sub2` 값
* `{aff_sub3}` 파트너URL로 전달된 `aff_sub3` 값
* `{aff_sub4}` 파트너URL로 전달된 `aff_sub4` 값
* `{aff_sub5}` 파트너URL로 전달된 `aff_sub5` 값
* `{event}` 이벤트명 (install, open, etc..)
* `{platform}` Device Platform (android or ios)
* `{device_model}` Device ModelName
* `{device_ip}` Device Ipv4 (0.0.0.0)
* `{datetime_utc}` Convertion DateTime UTC (ex. 2016-09-26 00:00:00)
* `{datetime_kst}` Convertion DateTime KST (ex. 2016-09-26 09:00:00)
* `{google_aid}` Android Google AID
* `{ios_ifa}` iOS IDFA
* `{android_id}` Android ID
* `{aid_or_ifa}` Android Google AID 나 iOS IDFA 중 존재하는 값을 전달
* `{trk_name}` 광고주트래킹 업체명
* `{user_agent}` 설치단말의 UserAgent
* `{remain_cap}` Affolio의 경우 일잔여 설치수

#### 예제
> `http://postback_url`?click_id={aff_click_id}&event={event}&ios_ifa={ios_ifa}&google_aid={google_aid}&d_model={device_model}&d_os={platform}&d_ip={device_ip}&sub1={aff_sub}&sub2={aff_sub2}&sub3={aff_sub3}&sub4={aff_sub4}&sub5={aff_sub5}&convertion_time={datetime_kst}
