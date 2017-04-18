RiseSDK for cocos2d-x
Version: 3.2
1, Copy file and initialize Activity
•	Copy IvySDK.h and IvySDK.cpp in demo to the directory of source code in your project
![before copy](assets/2.png) * copy risesdk.jar in demo to the same directory of your game project![after copy](assets/1.png)  
•	Initialize activity
@Override
protectedvoid onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
Cocos.onCreate(this);
    }

@Override
protectedvoid onResume() {
super.onResume();
Cocos.onResume(this);
    }

@Override
protectedvoid onPause() {
super.onPause();
Cocos.onPause();
    }

@Override
protectedvoid onDestroy() {
Cocos.onDestroy();
super.onDestroy();
    }

@Override
protectedvoid onActivityResult(int requestCode, int resultCode, Intent data) {
Cocos.onActivityResult(requestCode, resultCode, data);
super.onActivityResult(requestCode, resultCode, data);
    }
•	If you use proguard to obfuscate Java code, you should add the following rules:
-dontwarn com.unity3d.**
-keep classcom.android.client.** {
<methods>;
}

-keep classandroid.support.** {
*;
}

-keep classcom.core.async.** {
public*;
}

-keep classcom.core.common.** {
public*;
}

-keep classcom.core.network.** {
public*;
}

-keep classcom.core.view.** {
public*;
}
2, Add IvySDK.cpp to Android.mk
 
##3，ads API
* Full screen ads (also called as Interstitial): needs to configure the specific position for ads display. We have pre-defined the following positions:

IvySDK::showFullAd(IvySDK::AD_POS_GAME_START); // game start
IvySDK::showFullAd(IvySDK::AD_POS_GAME_PAUSE); // game pause
IvySDK::showFullAd(IvySDK::AD_POS_GAME_PASSLEVEL);// game pass level
IvySDK::onQuit();//call ads when exiting the game
IvySDK::showFullAd(IvySDK::AD_POS_GAME_CUSTOM); // you can customize the position to display full screen ads
Notice: Do not show full screen ads in onResume() and onPause() during the life cycle of activity
*Banner ads
staticconstint AD_POS_LEFT_TOP = 1;// show banner at the upper left position
staticconstint AD_POS_MIDDLE_TOP = 3;// show banner at the middle top position
staticconstint AD_POS_RIGHT_TOP = 6;// show banner at the upper right position
staticconstint AD_POS_MIDDLE_MIDDLE = 5;// show banner at the center position
staticconstint AD_POS_LEFT_BOTTOM = 2;// show banner at the lower left position
staticconstint AD_POS_MIDDLE_BOTTOM = 4;// show banner at the middle bottom position
staticconstint AD_POS_RIGHT_BOTTOM = 7;// show banner at the lower right position
	
 IvySDK.showBanner("default", IvySDK::AD_POS_MIDDLE_BOTTOM); // show banner at the center position
 IvySDK.closeBanner(); // close banner

##4, Faceboo API and Callback  
If you want to use Facebook related functions, you should follow this:
•	Define sms callback function and sign in
voidonReceiveSNSResult(int resultType, bool success, int extra) {
switch(resultType) {
case IvySDK::SNS_RESULT_LOGIN:
if (success) {
// now do your login logic, get profile, friends etc.
constchar* mestring = IvySDK::me();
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
if (extra >3) {
CCLOG("thank you challenge 3 friends, you will receive 10 golds.");
            }
break;
    }
}

// register your callback function during initialization
boolHelloWorld::init() {
  ...
IvySDK::registerSNSCallback(onReceiveSNSResult);
  ...
}
•	Notice: SNS_RESULT* is defined in "namespace IvySDK", you don’t need to redefine it
staticconstint SNS_RESULT_LOGIN = 1;
staticconstint SNS_RESULT_INVITE = 2;
staticconstint SNS_RESULT_CHALLENGE = 3;
staticconstint SNS_RESULT_LIKE = 4;
•	You can use the following Facebook related API:
// Facebook Login
IvySDK::login();

// Facebook Logout
IvySDK::logout();

// check whether Facebook account is logged in
IvySDK::isLogin();

//Facebook like
IvySDK::like();

// Facebook invite
IvySDK::invite();

// Challenge Facebook friends
IvySDK::challenge("challenge you", "speed coming....");

// Get Facebook data of players, and return data in json format {"id":"xxx", "name":"xxx", "picture":"/sdcard/.cache/xxxx"}
constchar* profileString = IvySDK::me();

// Get Facebook data of player's friends, and return data in json format: [{"id":"xxx", "name":"xxx", "picture":"/sdcard/.cache/xxxx"}, ...]
constchar* friendString = IvySDK::friends();
5, In-app Purchase API and Callback
When you use this API, you should follow this:
•	register your payment callback function
// Define your billing id
#defineBILLING_ID_ACTIVE_GAME1
#defineBILLING_ID_BUY_CAR2

// Deal with the following behavior after payment succeeded
staticvoidonPaymentSuccess(int billId) {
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
voidHelloWorld::onPaymentResult(int resultCode, int billingId) {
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
boolHelloWorld::init() {
  ...
IvySDK::registerPaymentCallback(onPaymentResult);
  ...
}
•	Notice: PAYMENT_RESULT* is defined in "namespace IvySDK", you don’t need to redefine it
staticconstint PAYMENT_RESULT_SUCCESS = 0;
staticconstint PAYMENT_RESULT_CANCEL = 1;
staticconstint PAYMENT_RESULT_FAILURE = 2;
•	Call billing API
IvySDK::pay(BILLING_ID_ACTIVE_GAME);
6, Video Ads API and Callback
Reward Ads is video ads. When players finish watching a video, you can give them rewards like gold/gem or any other item:
•	Register video callback function
#defineREWARD_ID_GOLD1
#defineREWARD_ID_CAR2

// Define the callback function. This function should be a global function or class member function
voidonRewardAdResult(bool success, int rewardId) {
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

boolHelloWorld::init() {
  ...
IvySDK::registerRewardAdCallback(onFreecoinResult);
  ...
}
•	Call video ads API
// check whether video play is supported
bool has = IvySDK::hasRewardAd();
if (has) {
IvySDK::showRewardAd(REWARD_ID_GOLD);
}
7, Umeng Analytics
// Track the number of levels played, the parameter is level Id, such as "levelId_01" stands for level 1 
voidUM_startLevel(constchar* level)
//Track times for level failure
void UM_failLevel(constchar* level)
// Track times for level completed
void UM_finishLevel(constchar* level)
//Track data of player's level
void UM_setPlayerLevel(int levelId)
//Track times for entering certain page, the parameter is the page name, like "mainPage"
void UM_onPageStart(constchar* pageName)
//Track times for exiting certain page 
void UM_onPageEnd(constchar* pageName)
//Track data of customizable events: "onclick" stands for the number of clicks.
void UM_onEvent(constchar* eventId)
//Track data of customizable events, like "button1", "onclick" can be used to track the number of clicks for button1
void UM_onEvent(constchar* eventId, constchar* tag)
8, Others
Download an image and cache it (without callback)
constchar* path = IvySDK::cacheUrl("http://img.google.com/xxxxxx.png");
// do your works, you can query the path whether exists or not after 5 seconds

If you want to cache an url and get a callback from system, you can follow this:
•	Define callback function

constint TAG_BITMAP = 1;

voidonCacheUrlResult(int tag, bool success, constchar* path) {
switch(tag) {
case TAG_BITMAP:
CCLOG("download bitmap result success ? %d, path is %s", success ? 1 : 0, path);
break;
  }
}

// register your callback function during initialization

boolHelloWorld::init() {
  ...
IvySDK::registerCacheUrlCallback(onCacheUrlResult);
  ...
}
•	Download
// download a bitmap and cache it with callback
IvySDK::cacheUrl(TAG_BITMAP, "http://img.google.com/xxxxxx.png");
•	other misc
// get system configurations
constchar* config = IvySDK::getConfig(IvySDK::CONFIG_KEY_APP_ID);
int appId = itoa(config);

// the configurations are defined in namespace IvySDK
// you should NOT define these again
staticconstint CONFIG_KEY_APP_ID = 1;
staticconstint CONFIG_KEY_LEADER_BOARD_URL = 2;
staticconstint CONFIG_KEY_API_VERSION = 3;
staticconstint CONFIG_KEY_SCREEN_WIDTH = 4;
staticconstint CONFIG_KEY_SCREEN_HEIGHT = 5;
staticconstint CONFIG_KEY_LANGUAGE = 6;
staticconstint CONFIG_KEY_COUNTRY = 7;
staticconstint CONFIG_KEY_VERSION_CODE = 8;
staticconstint CONFIG_KEY_VERSION_NAME = 9;
staticconstint CONFIG_KEY_PACKAGE_NAME = 10;

// query an app whether installed or not
constchar* appPackageName = "com.yes.good";
if (IvySDK::hasApp(appPackageName)) {
// launch this app
IvySDK::launchApp(appPackageName);
} else {
// go to play store for this app
IvySDK::getApp(appPackageName);
}

