Welcome to the cocos2d-x wiki!
# RiseSDK for cocos2d-x
## Version: 3.2

## 1,  Copy file and initialize Activity

* Copy IvySDK.h and IvySDK.cpp in demo to the directory of source code in your project
![](https://github.com/IvySdk/cocos2d-x/blob/master/assets/2.png)
* copy risesdk.jar in demo to the same directory of your game project!
![](https://github.com/IvySdk/cocos2d-x/blob/master/assets/1.png)

* Initialize activity
```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        Cocos.onCreate(this);
    }

    @Override
    protected void onResume() {
        super.onResume();
        Cocos.onResume(this);
    }

    @Override
    protected void onPause() {
        super.onPause();
        Cocos.onPause();
    }

    @Override
    protected void onDestroy() {
        Cocos.onDestroy();
        super.onDestroy();
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        Cocos.onActivityResult(requestCode, resultCode, data);
        super.onActivityResult(requestCode, resultCode, data);
    }
```

* If you use proguard to obfuscate Java code, you should add the following rules:
```java
-dontwarn com.unity3d.**
-keep class com.android.client.** {
    <methods>;
}

-keep class android.support.** {
    *;
}

-keep class com.core.async.** {
    public *;
}

-keep class com.core.common.** {
    public *;
}

-keep class com.core.network.** {
    public *;
}

-keep class com.core.view.** {
    public *;
}

```

## 2, Add IvySDK.cpp to Android.mk
![](https://github.com/IvySdk/cocos2d-x/blob/master/assets/risesdk-cocos-f91ad.png)
## 3, ads API

* Full screen ads (also called as Interstitial): needs to configure the specific position for ads display. We have pre-defined the following positions:
```cpp
IvySDK::showFullAd(IvySDK::AD_POS_GAME_START); // game start
IvySDK::showFullAd(IvySDK::AD_POS_GAME_PAUSE); // game pause
IvySDK::showFullAd(IvySDK::AD_POS_GAME_PASSLEVEL);// game pass level
IvySDK::onQuit();//call ads when exiting the game
IvySDK::showFullAd(IvySDK::AD_POS_GAME_CUSTOM); // you can customize the position to display full screen ads
```
Notice: Do not show full screen ads in onResume() and onPause() during the life cycle of activity

* Banner ads
```cpp
 static const int AD_POS_LEFT_TOP = 1;// show banner at the upper left position
 static const int AD_POS_MIDDLE_TOP = 3;// show banner at the middle top position
 static const int AD_POS_RIGHT_TOP = 6;// show banner at the upper right position
 static const int AD_POS_MIDDLE_MIDDLE = 5;;// show banner at the center position
 static const int AD_POS_LEFT_BOTTOM = 2;// show banner at the lower left position
 static const int AD_POS_MIDDLE_BOTTOM = 4;// show banner at the middle bottom position
 static const int AD_POS_RIGHT_BOTTOM = 7;// show banner at the lower right position
	
 IvySDK.showBanner("default", IvySDK::AD_POS_MIDDLE_BOTTOM); // show banner at the center position
 IvySDK.closeBanner(); // close banner
 ```
## 4, Faceboo API and Callback 
If you want to use Facebook related functions, you should follow this:
* Define sms callback function and sign in
```cpp
void onReceiveSNSResult(int resultType, bool success, int extra) {
    switch(resultType) {
        case IvySDK::SNS_RESULT_LOGIN:
            if (success) {
                // now do your login logic, get profile, friends etc.
                const char* mestring = IvySDK::me();
                CCLOG("me string is %s", mestring);
            }
            break;

        case IvySDK::SNS_RESULT_LIKE:
            if (success) {
                CCLOG("thank you for like us.");
            }
            break;

        case IvySDK::SNS_RESULT_INVITE:
            if (success) {
                CCLOG("thank you invite your friends. you will receive 10 golds.");
            }
            break;

        case IvySDK::SNS_RESULT_CHALLENGE:
            if (extra > 3) {
                CCLOG("thank you challenge 3 friends, you will receive 10 golds.");
            }
            break;
    }
}

// register your callback function during initialization
bool HelloWorld::init() {
  ...
  IvySDK::registerSNSCallback(onReceiveSNSResult);
  ...
}
```
* Notice: SNS_RESULT* is defined in "namespace IvySDK", you don’t need to redefine it
```cpp
static const int SNS_RESULT_LOGIN = 1;
static const int SNS_RESULT_INVITE = 2;
static const int SNS_RESULT_CHALLENGE = 3;
static const int SNS_RESULT_LIKE = 4;
```

* You can use the following Facebook related API:
```cpp
// fackbook Login
IvySDK::login();

//fackbook Logout
IvySDK::logout();

// check whether Facebook account is logged in
IvySDK::isLogin();

//Facebook like
IvySDK::like();

// Facebook invite
IvySDK::invite();

// Challenge Facebook friends
IvySDK::challenge("challenge you", "speed coming....");

// Get Facebook data of players, and return data in json format {"id":"xxx", "name":"xxx","picture":"/sdcard/.cache/xxxx"}
const char* profileString = IvySDK::me();

// Get Facebook data of player's friends, and return data in json format: [{"id":"xxx", "name":"xxx", "picture":"/sdcard/.cache/xxxx"}, ...]
const char* friendString = IvySDK::friends();
```

## 5, In-app Purchase API and Callback
When you use this API, you should follow this:
* register your payment callback function
```c++
// Define your billing id
#define BILLING_ID_ACTIVE_GAME 1
#define BILLING_ID_BUY_CAR 2

// Deal with the following behavior after payment succeeded
static void onPaymentSuccess(int billId) {
	switch (billId) {
	case BILLING_ID_ACTIVE_GAME:
		CCLOG("game actived!");
    // do your logic here
		break;

    case BILLING_ID_BUY_CAR:
    // do your logic here
        break;
	}
}

// Define the callback function. This function should be a global function or class member function
void HelloWorld::onPaymentResult(int resultCode, int billingId) {
    CCLOG("billing %i result code %i", billingId, resultCode);
	switch (resultCode) {
	case IvySDK::PAYMENT_RESULT_SUCCESS:
		onPaymentSuccess(billingId);
		break;

	default:
		CCLOG("billing %i result code %i", billingId, resultCode);
		break;
	}
}

// register your callback function during initialization
bool HelloWorld::init() {
  ...
  IvySDK::registerPaymentCallback(onPaymentResult);
  ...
}
```
* Notice: PAYMENT_RESULT* is defined in "namespace IvySDK", you don’t need to redefine it
```cpp
static const int PAYMENT_RESULT_SUCCESS = 0;
static const int PAYMENT_RESULT_CANCEL = 1;
static const int PAYMENT_RESULT_FAILURE = 2;
```

* Call billing API
```c++
IvySDK::pay(BILLING_ID_ACTIVE_GAME);
```

## 6, Video Ads API and Callback
Reward Ads is video ads. When players finish watching a video, you can give them rewards like gold/gem or any other item:
* Register video callback function
```c++
#define REWARD_ID_GOLD 1
#define REWARD_ID_CAR 2

// Define the callback function. This function should be a global function or class member function
void onRewardAdResult(bool success, int rewardId) {
  if (success) {
    CCLOG("receive reward %i", rewardId);
    // do your logic here
    switch(rewardId) {
      case REWARD_ID_CAR:
      // do your logic
      break;

      case REWARD_ID_GOLD:
      //do your logic
      break;

      ...
    }
  }
}

// Register your callback function during initialization
bool HelloWorld::init() {
  ...
  IvySDK::registerRewardAdCallback(onFreecoinResult);
  ...
}
```
* Call video ads API
```c++
// check whether video play is supported
bool has = IvySDK::hasRewardAd();
if (has) {
  IvySDK::showRewardAd(REWARD_ID_GOLD);
}
```
## 7, Umeng Analytics
```c++
// Track the number of levels played, the parameter is level Id, such as "levelId_01" stands for level 1 
void UM_startLevel(const char* level)
//Track times for level failure
void UM_failLevel(const char* level)
// Track times for level completed
void UM_finishLevel(const char* level)
//Track data of player's level
void UM_setPlayerLevel(int levelId)
//Track times for entering certain page, the parameter is the page name, like "mainPage"
void UM_onPageStart(const char* pageName)
//Track times for exiting certain page 
void UM_onPageEnd(const char* pageName)
//Track data of customizable events: "onclick" stands for the number of clicks.
void UM_onEvent(const char* eventId)
//Track data of customizable events, like "button1", "onclick" can be used to track the number of clicks for button1
void UM_onEvent(const char* eventId, const char* tag)
```
## 8,Others
Download an image and cache it (without callback)
```cpp
const char* path = IvySDK::cacheUrl("http://img.google.com/xxxxxx.png");
// do your works, you can query the path whether exists or not after 5 seconds
```
If you want to cache an url and get a callback from system, you can follow this:
* Define callback function
```cpp
const int TAG_BITMAP = 1;

void onCacheUrlResult(int tag, bool success, const char* path) {
  switch(tag) {
    case TAG_BITMAP:
    CCLOG("download bitmap result success ? %d, path is %s", success ? 1 : 0, path);
    break;
  }
}

// register your callback function during initialization
bool HelloWorld::init() {
  ...
  IvySDK::registerCacheUrlCallback(onCacheUrlResult);
  ...
}
```
* exit game
```cpp
IvySDK::onQuit();
```
* rate
```cpp
IvySDK::rateUs();
```
* Download
```cpp
// download a bitmap and cache it with callback
IvySDK::cacheUrl(TAG_BITMAP, "http://img.google.com/xxxxxx.png");
```

* other misc
```cpp
// get system configurations
const char* config = IvySDK::getConfig(IvySDK::CONFIG_KEY_APP_ID);
int appId = itoa(config);

// the configurations are defined in namespace IvySDK
// you should NOT define these again
static const int CONFIG_KEY_APP_ID = 1;
static const int CONFIG_KEY_LEADER_BOARD_URL = 2;
static const int CONFIG_KEY_API_VERSION = 3;
static const int CONFIG_KEY_SCREEN_WIDTH = 4;
static const int CONFIG_KEY_SCREEN_HEIGHT = 5;
static const int CONFIG_KEY_LANGUAGE = 6;
static const int CONFIG_KEY_COUNTRY = 7;
static const int CONFIG_KEY_VERSION_CODE = 8;
static const int CONFIG_KEY_VERSION_NAME = 9;
static const int CONFIG_KEY_PACKAGE_NAME = 10;

// query an app whether installed or not
const char* appPackageName = "com.yes.good";
if (IvySDK::hasApp(appPackageName)) {
  // launch this app
  IvySDK::launchApp(appPackageName);
} else {
  // goto play store for this app
  IvySDK::getApp(appPackageName);
}
```
