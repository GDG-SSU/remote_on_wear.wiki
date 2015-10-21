#####본 문서는 [QRemote 예제](https://github.com/GDG-SSU/remote_on_wear/tree/develop/QRemote_SDK_sample)와 [LG QRemote SDK 개발자 문서](http://developer.lge.com/resource/mobile/RetrieveDocDevLibrary.dev)를 보고 알게 된 개발에 필요한 지식을 적어 놓았습니다.

현재(2015년 10월 18일 기준) QRemoteSDK를 이용하여 컨트롤 가능한 디바이스는 다음과 같습니다.
- TV (TV)
- 셋톱박스 (STB)
- 오디오 (AUDIO)
- DVD (DVD)
- 프로젝터 (PROJECTOR)
- 에어콘 (AIRCON)

각각 기기마다 제공하는 세부적인 기능에 대해서는 [`IRFunctionLabels` 코드를 통한 QRemote가 컨트롤 가능한 기능들 안내](https://github.com/GDG-SSU/remote_on_wear/wiki/IRFunctionLabels-%EC%BD%94%EB%93%9C%EB%A5%BC-%ED%86%B5%ED%95%9C-QRemote%EA%B0%80-%EC%BB%A8%ED%8A%B8%EB%A1%A4-%EA%B0%80%EB%8A%A5%ED%95%9C-%EA%B8%B0%EB%8A%A5%EB%93%A4-%EC%95%88%EB%82%B4)를 참고하세요.

#### 1. IR을 사용하기위한 기본 준비
IR을 통해 장치의 전원을 켜거나, 볼륨을 조절하거나 하는 신호를 보내기위해서는 `IRBlaster` 객체를 활용해야합니다. `IRBlaster` 객체를 활용하기 앞서서 QRemote SDK를 활용하려는 개발자들은 `IRBlaster.getIRBlaster(Context, IRBlasterCallBack)`을 사용하여 `IRBlaster` 인스턴스를 초기화 시켜야합니다.

그리고 `IRBlaster` 객체가 LG스마트폰에 기본적으로 내장되어있는 `IRService`와 통신하기위해서는 `getIRBlaster()`에 인자로 들어가는 `IRBlasterCallBack`을 활용합니다. `IRBlasterCallBack`을 이용해 다뤄줘야할 처리는 [QRemoteSDK_Sample Activity의 176번째 줄부터 시작되는 코드를 살펴보시면 됩니다.](https://github.com/GDG-SSU/remote_on_wear/blob/develop/QRemote_SDK_sample/app/src/main/java/com/lge/qremotesdk/sample/QRemoteSDK_Sample.java)

잊지말아야할 것이 있습니다. 더이상 IR관련한 액션을 유저가 하지 않을 상황이라고 판단되면, 애플리케이션과 `IRService`가 지속적으로 커뮤니케이션하여 배터리 리소스를 잡아먹는 일을 발생시키지 않기위해 `IRBlaster`의 `close()`를 활용하여 동작을 멈춰주어야 합니다.
대표적인 활용 예로써는 `Activity`의 `OnStop()`에서 `mIRblaster.close()`를 처리해주는 예를 들 수 있습니다.

#### 2. 컨트롤 할 LG가전을 추가하기
QRemote SDK는 SDK가 컨트롤 할 수 있는 LG가전 기기들에 대한 최신 정보 리스트과 해당 기기가 처리 할 수 있는 기능들에 대한 정보를 내부 데이터베이스에 저장하고 있습니다. 개발자는 LG QRemote SDK를 통해 컨트롤 할 가전을 추가하고 해당 가전에 대한 데이터를 내부 데이터베이스를 통해 가져오는 방법을 두 가지 형태로 선택 할 수 있습니다.

첫번째로, 개발자는 `IRBlaster`의 `addDevice()`를 통해 유저가 직접 자신의 컨트롤 할 LG가전을 추가하는 UI의 화면을 `Intent`를 이용해 띄울 수 있습니다.

![Screen for adding a device](http://developer.lgmobile.com/MOBILE_HELP/topic/lge.mobilesdk.LGQRemote.api/ImagesExt/image13_12.jpg)

위 화면을 통해 유저가 가전을 선택하여 해당 가전을 컨트롤 할 수 있도록 할 수 있습니다. 뿐만 아니라 `addTvDevice()` 혹은 `addStbDevice()`로 유저가 특정 카테고리의 가전 중에서 선택하게끔 할 수 있습니다.

두번째로, 개발자는 `IRBlaster`의 `addDeviceDefaultRoom()`를 통해 유저가 현재 있는 공간에 존재하는 LG가전들을 등록 할 수 있습니다. (*정확하지 않습니다)

등록 된 LG가전을 등록해제하는 법도 있습니다. 하지만 해커톤에서 본 기능을 활용할 가능성은 크지 않으니 직접 SDK문서를 보는 것을 추천드립니다.

#### 3. IR을 이용해 가전을 컨트롤하기
"2. 컨트롤 할 LG가전을 추가하기"에서 컨트롤 할 가전의 리스트를 가져왔다면 해당 가전의 기능을 IR로 다룰 수 있어야합니다.
이것은 꽤 간단합니다.

위에서 이야기한 `addDevice()`를 통해 유저가 LG가전을 추가했다면, `IRBlaster`의 `getDevices()`를 이용하여 컨트롤 할 수 있는 LG가전들의 리스트를 Device 객체의 배열 형태로 가져올 수 있습니다.

컨트롤 할 디바이스들에 대한 정보를 `Device[]`형태로 가져왔으며, IR을 통해 기능을 수행하는 방법은 다음과 같습니다.

`IRBlaster` 객체의 `sendIR(new IRAction(mDeviceId, mFunctionID)` 메소드를 활용하면 해당 기능을 IR로 쓸 수있게 되는데, 여기에 들어가는 `mDeviceId`,와 `mFunctionID`는 `getDevices()`를 통해 얻은 `Device` 객체를 통해 본 데이터에 접근이 가능합니다.

#### 4. IRData를 학습하고 활용하기

* 이 기능은 LG 스마트폰에서만 가능합니다
* 기능을 활용하게 된다면 예제의 `LearnTestDialogFragment`를 그대로 사용하는것도 좋을 것 같습니다 [링크](https://github.com/GDG-SSU/remote_on_wear/blob/develop/QRemote_SDK_sample/app/src/main/java/com/lge/qremotesdk/sample/LearnTestDialogFragment.java)
* 해커톤에 필수적인 내용은 아닐수도 있습니다

LG 스마트폰을 TV 리모콘이나 에어컨 리모콘과 4인치정도의 거리를 두고 해당 리모콘이 하는 기능을 QRemote SDK를 활용하여 학습하는 것이 가능합니다.

![Instructions for IR learning](http://developer.lgmobile.com/MOBILE_HELP/topic/lge.mobilesdk.LGQRemote.api/ImagesExt/image13_35.jpg)

`IRBlaster`의 `startIrLearning()` 메소드를 통해 학습을 시작 할 수 있으며, `IRBlasterCallback` 인터페이스를 이용하여 `learnIRCompleted(int status)` 이벤트를 처리 할 수 있습니다.

학습 된 기능을 `IRBlaster` 객체의 `addLearnedIrFunction(deviceId, learnedFunctionName)` 메소드를 이용하여 기능의 ID값을 생성 할 수 있습니다. 그리고 생성된 기능의 ID값을 `IRBlaster`의 `sendIR(new IRAction(deviceId, learnedFunctionId, sendformillisecond))` 메소드의 인자로 담아 IR Action을 수행하여 기능을 다룰 수 있습니다.

#### 5. Raw IR Data / Android `ConsumerIRManager` 기능에 대한 소개 및 이 SDK기능의 비효용성
LG QRemote SDK에서는 Raw IR Data를 송신하는 방법을 제공하며, Android SDK자체에서도 `ConsumerIRManager`를 통해 비슷한 기능을 제공합니다. 다만 이러한 기능은 해당 가전의 기능이 어떤 패턴의 IR Signal을 지니고 있는지를 알아야 하기 때문에 우리가 해커톤에서 활용할 기능은 아니라고 생각합니다.

그리하여 본 기능에 대한 내용은 이곳에 적지 않겠습니다.

### 6. 기타 여담
IR Function Labels와 Result Codes에 대한 내용은 SDK 레퍼런스와 같은 내용이기 때문에 직접 본 문서를 보는 것이 적절 할 것 같습니다. 