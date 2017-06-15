# Dementer Android SDK 적용가이드

## 1. 빌드하기
 > Android Studio 오른쪽에 있는 Gradle Projects에서 DementorAuthLibrary_PayNow -> other -> exportJar 을 하게될경우 Library 폴더 내부에 release/DementorLibrary.jar가 생성 됩니다.



## VISCUIT SDK 구성
- DementorLibrary.jar
- Dementor Resource


## SDK 적용하기

###  1. AdroidManifest.xml 설정
####  1.1 퍼미션 추가
```ruby
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.VIBRATE"/>
```


##### 1.2 Activity 추가
```xml
<activity
    android:name="kr.co.dementorauth.DementorRegActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:screenOrientation="portrait"
    android:launchMode="singleTop">
</activity>

<activity
    android:name="kr.co.dementorauth.DementorAuthActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:screenOrientation="portrait"
    android:launchMode="singleTop">
</activity>
```

### 2. Dementer 사용하기


#### 2.1 라이브러리 IMPORT
1. DementorLibrary.jar를 프로젝트 내에 library로 import 한다.(ex./libs)
2. DementorResource.zip을 압축을 풀어서 프로젝트의 res폴더에 압축을 풀거나 새로운 모듈을 생성해서 추가한다.


#### 2.2 DementorController 획득하기
> 디멘터 그래픽인증은 DementorController를 통해 제어가 가능합니다.

```java
DementorController.getInstance();
```

#### 2.3 서버 주소 및 포트 등록
> 그래픽인증 서버 주소와 포트를 설정한다.

```java
void setHost(String host);
void setPort(int port);
```


#### 2.4 사용자 키 등록 화면 호출

```java
void register (Context ctx, String CTN, String deviceID, String titile, OnDementerFinishedListener listener);
```
- ``ctx`` 		: Activity를 시작하는데 사용될 Context
- ``CTN`` 		: 전화번호
- ``deviceID`` 	: 기기의 고유 번호
- ``title`` 	: Activity의 상단 타이틀바에 표시되는 타이틀명
- ``listener``	: 디멘터 라이브러리에서 최종 작업 작업이 끝났음을 알리는 Interface

#### 2.5 사용자 인증 화면 호출

```java
void auth (Context ctx, String CTN, String deviceID, String title, OnDementerFinishedListener listener)
```

- ``ctx`` 		: Activity를 시작하는데 사용될 Context
- ``CTN`` 		: 전화번호
- ``deviceID`` 	: 기기의 고유 번호
- ``title`` 	: Activity의 상단 타이틀바에 표시되는 타이틀명
- ``listener``	: 디멘터 라이브러리에서 최종 작업 작업이 끝났음을 알리는 Interface

#### 2.6 이벤트 콜백 등록

```java
void setOnDementorStatusListener (OnDementorStatusListener listener)
```
- ``listener``	: 디멘터 라이브러리에서 최종 작업 작업이 끝났음을 알리는 Interface


#### 2.7 OnDementorFinishedListener 이벤트
```java
void onDementorCreate(Activity activity);
```
* 인증 및 키 등록 Activity onCreate 콜백
	- ``activity`` 		: 현재 화면에 보여지고 있는 디멘터 라이브러리의 Activity

```java
void onDementorResume(Activity activity);
```
* 인증 및 키 등록 Activity onResume 콜백
	- ``activity`` 		: 현재 화면에 보여지고 있는 디멘터 라이브러리의 Activity

```java
void onDementorPause(Activity activity);
```
* 인증 및 키 등록 Activity onPause 콜백
	- ``activity`` 		: 현재 화면에 보여지고 있는 디멘터 라이브러리의 Activity

```java
void onBack(Activity activity);
```
* Activity 종료에 대한 콜백
    - ``activity`` : 현재 화면에 보여지고 있는 디멘터 라이브러리의 Activity

```java
 void onDementorFinished (String verificationCode, String errCode, FragmentManager fm, int id, DementorConnectRetry retry, String version, String message)
```
* 등록, 인증에서 사용자가 입력 완료시 디멘터 서버와 디멘터 라이브러리간 통신 종료 후 호출
    -	``verificationCode`` : 검증 코드(OTK:One Time Key)
    -	``errCode`` : 에러 코드, 에러가 없을시 null
    -	``fm`` : 어플의 Fragment를 디멘터 라이브러리 화면에 붙이기 위한 FragmentManager
    -	``id`` : 어플의Fragment를 디멘터 라이브러리 화면에 붙일 Resource id
    -	``retry`` : 통신 재시도를 위한 Interface
    -	``version`` : 디멘터 라이브러리의 버전
    -	``message`` : 서버에서 내려준 메세지


#### 2.8 DementorConnectRetry 인터페이스
> 통신 실패시 통신을 재시도하기 위한 Interface

* 마지막 진행된 통신을 다시 시도
```java
 void retry();
```

#### 2.9 기타 메소드
```java
String getUrlString();
String getDementorVersion();
```
- ``getUrlString`` 			: 현재 접속하고 있는 URL 반환
- ``getDementorVersion`` 	: 현재 라이브러리의 버전 반환