## Crosstarget Postback URL

#### 제약사항
  - 모든값은 UTF-8로 URLEncode되어 전달됩니다.
  - action값은 기본 `install`을 사용하며, CPI가 아닐경우 사전협의합니다.
  - 적합한 값이 존재하지 않을시엔 필드를 제외하거나 값을 공백으로 전달합니다.

#### URL 형식
* http://[도메인]/[버전]/[파트너명]/postback
* 예제) http://c.a-link.co.kr/v0/crosstarget/postback

#### 규격
* `google_aid` (Recommend) Android Google AID
* `ios_ifa` (Recommend) iOS IDFA
* `clk_id` <u>**(포스트백 전달 시 필수값)**</u> 크로스타겟에서 전달했던 Unique transaction id. 
* `action` (Recommend) 전환이벤트
* `datetime` 전환발생시간(YYYY-MM-DD HH:II:SS). KST타임존을 기준한다. 늦은 포스트백이 발생할 수 있으므로, 가능하면 실제 전환이 발생한 시간을 전달하며, 전달하지 않을시 포스트백 수신시간을 기준한다.
* `device_ip` 사용자 IP
* `device_model` 사용자 기기명
* `user_agent` 사용자 UserAgent
* `timestamp` 전환발생시간(Timestamp). datetime 필드가 존재할 경우 datetime이 우선시 된다.
* `package_name` App PackageName
* `country` 사용자 접속국가
* `language` 사용자 사용언어
* `device_name` 사용자 기기명칭(코드값이 아닌 명칭)
* `device_brand` 사용자 기기브랜드(Samsung, Apple 등)
* `sdk_version` APP SKD버젼정보
* `os_version` OS버젼정보
* `revenue` 상품금액(숫자만 지원)
* `isp` 네트워크제공업체
* `reject_reason` 반려사유

#### 예제
> `http://crosstarget_postback_url`?clk_id=&action=install&google_aid=&ios_ifa=&datetime=2016-11-21+06%3A17%3A25&&device_ip=127.0.1.1&device_model=SM-G925K&user_agent=Mozilla%2F5.0+%28Linux%3B+Android+6.0.1%3B+SM-G925K+Build%2FMMB29K%3B+wv%29+AppleWebKit%2F537.36+%28KHTML%2C+like+Gecko%29+Version%2F4.0+Chrome%2F54.0.2840.85+Mobile+Safari%2F537.36

