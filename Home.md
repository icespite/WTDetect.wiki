# Why OpenWPM-mobile and WTPatrol are not suitable for the job?

WTDtect's process from data collection to analysis is different from these two. In a nutshell, they are both plugins that magically modify the browser, OpenWPM-mobile to emulate Android as much as possible, and WTPatrol to run directly on Android phones. After that they both flagged potential tracking behaviors through filter lists, and finally there was a large-scale analysis of these sites.

From the data collection process, they are analyzing the mobile versions of various popular websites, while we are analyzing the web content of third-party libraries in Android. The web here is only formally similar to what they analyze, but in reality it is completely different.

First of all, although the third library for Android can load advertisements through http requests, its purpose is not to display a web page that can be accessed by a browser. These URLs are generally not directly accessible to the user, nor do they act as a dependency on a website, and they serve a different goal than "serving content through a web page". This is an important reason why filter lists are largely ineffective.

In fact, when you visit them directly with a browser, they often don't fully load their dependencies or display ad content and hide their behavior. For example, [https://sf3-fe-tos.pglstatp-toutiao.com/obj/ad-pattern/renderer/675c4f/index.html](https://sf3-fe-tos.pglstatp-toutiao.com/obj/ad-pattern/renderer/675c4f/index.html) is an advertisement html loaded in the TalkingData sdk, and there is no advertisement content when you access it directly through a browser. But WTDetect can catch the advertisement content when the app is running.

WTDetect fetched (under the body tag is the ad):

![](https://github.com/icespite/WTDetect/blob/main/images/image1.png)

Fetched directly with browser access (no content under the body tag):

![](https://github.com/icespite/WTDetect/blob/main/images/image2.png)

In other words, the data collection process of the above paper is completely invalid for our research objectives.

Furthermore, since they are in the form of third-party libraries in Android, there is no browser as a ready tool, and both OpenWPM-mobile and WTPatrol rely on browser extensions, which means that not only are they not able to collect data in full, but it can even be argued that they are completely unable to cope with current scenarios, let alone collect dynamic information such as API calls. Therefore, it is extremely difficult to recover source files and collect dynamic messages by directly accessing URLs like OpenWPM, our solution is to recover the actual HTML and JS files displayed and executed from the webview at runtime via frida.

The third is that our analysis revealed that many third-party libraries take advantage of Android's file-loading format by implementing ad-loaded pages stored in assets or hard-coded and then released into Android system files at runtime and deleted after running. Afterwards the dependencies are loaded through a form similar to the one below, which further leads to openwpm and WTPatrol not being able to properly analyze and load the pages and dependency files.

```javascript
const scriptSrc = 'file:///storage/emulated/0/Android/data/com.justdeveloper.capiso/files/al/o609efb3_ 946c89268c09359505ba89e23a41de3700c5a954_v1_js_load.js'
```

```html
<script type="text/javascript" src="file:///android_asset/article/js/android.js"></script>
```

Overall, the two papers mentioned above rely heavily on the browser as a tool, while WTDetect faces a more complex situation.

Compared to desktop tracking, the third-party websites of these SDKs have unique tracking characteristics. Detailed explanations can be found at: [Differences from Desktop Tracking](https://github.com/icespite/WTDetect/wiki#differences-from-desktop-tracking).

From the classification and tagging process perspective, we have improved and optimized the classifier by moving away from relying solely on unreliable filter lists and proposing a detection method based on static taint propagation.

# Differences from desktop tracking.

## What information third-party websites like to collect?

Both third-party websites and normal websites may collect browser-related information, screen information, language information, etc. to generate fingerprints. However, fingerprints of third-party websites prefer to collect **application and platform information (app name, package name, etc.), various ID numbers, platform-related information (Android, iOS)** and other device and user information. The information that third-party websites prefer to collect is as follows:

+ Browser information: browser name, version, UA, etc.
+ OS information: OS name, version, etc.
+ Device information: screen length, width, resolution, device model, device manufacturer, network type
+ Language settings, geographic location, UTM parameters, IP address
+ Performance data: number of js files, number of cached files, etc.
+ Application information: app ID, app name, app installation ID, app package name

e.g. https://lp.pinduoduo.com/poros/h5 

The following shows the information collected by this ad library.

1. Collection of **browser types**

```js
var f = {
    MiniProgram: /miniprogram/i,
    WeChat: /MicroMessenger/i,
    QQ: /QQ\/[\d\.]+\s+/i,
    Baidu: /baidubrowser/i,
    Sogou: /sogoumobilebrowser/i,
    UC: /UCBrowser/i,
    QH: /qhbrowser/i,
    Chrome: /Chrome/i,
    Firefox: /Firefox/i,
    Safari: /Safari/i
};

function I(e) {
    return Object.keys(f).find(function(r) {
        return f[r].test(e);
    }) || "Unknown";
}
```

2. Collection of **network types**

```js
var p = {
    wifi: 1,
    "2g": 2,
    "3g": 3,
    "4g": 4
};

var w = navigator.connection && (navigator.connection.effectiveType || navigator.connection.type);
var networkType = p[w] || 0;
```

3. Collected **Platform information**

```js
function P() {
    var e = navigator.userAgent;
    var platform = {
        isAndroid: /Android/i.test(e),
        isIos: /iPhone|iPad|iPod/i.test(e),
        isMiniProgram: /miniprogram/i.test(e),
        isWeChat: /MicroMessenger/i.test(e),
        isQQ: /QQ\/[\d\.]+\s+/i.test(e),
        isWeibo: /Weibo/i.test(e),
        isTinyNativePlatform: /phh_android_version/i.test(e) || /phh_ios_version/i.test(e)
    };
    return platform;
}
```

4. Collected **OS version information**

```js
function J(e) {
    var platform = P();
    var version = '';
    if (platform.isAndroid) {
        version = (e.match(/Android (\d+).?(\d+)?/i) || [])[1] || '';
    } else if (platform.isIos) {
        version = (e.match(/os (\d+)_?(\d+)?/i) || [])[1] || '';
    }
    return version;
}
```

5. Fetched **cookie**, mainly focusing on the api_uid field

```js
function getCookies() {
    var cookie = document.cookie;
    var arr = cookie.split(";");
    var index;
    var cookieMap = {};
    for (var i = 0; i < arr.length; i++) {
        index = arr[i].indexOf("=");
        cookieMap[arr[i].slice(0, index).trim()] = arr[i].slice(index + 1).trim();
    }
    return {
        apiUid: cookieMap["api_uid"]
    };
}
```

6. The primary information collected includes, but is not limited to: city, province, device model, browser version, operating system version, device manufacturer, and various ID numbers

```js
var query = (window._parseQuery = parse)(window.location.search),
        ads_channel = query.ads_channel,
        cookieMap = getCookies(),
        apiUid = cookieMap.api_uid,
        city = "北京市",
        province = "北京市",
        modelByRiskControl = "Redmi K30 Pro",
        model = "redmi k30 pro",
        osVersion = "13",
        chromeVer = "124.0.6367.123",
        mftr = "xiaomi",
        clientTime = Date.now();

    var finalQueryStr = stringify(assign({
        api_uid: apiUid,
        client_time: clientTime
    }, query, {
        "second_material_id": "1",
        "jump_id": "1226",
        "ds_id1": "11",
        "abs_id": "165973",
        "template_id": "0",
        "style_id": "35913",
        "apk_id": "209",
        "city_lvl": "1",
        "city": city,
        "trigger_type": "4",
        "unfrm_pos_union": "联盟",
        "platform": "android",
        "model_by_risk_control": modelByRiskControl,
        "request_time": "1719321626192",
        "model_price": "2999",
        "province": province,
        "ads_rta_id": "12872",
        "chrome_ver": chromeVer,
        "model": model,
        "pdd_ads_pos": "INVENTORY_UNION_SLOT_REWARDED_VIDEO",
        "model_lvl": "3",
        "mftr": mftr,
        "lp_system_version": "13",
        "os_version": osVersion,
        "pdd_ads_csite": "900000001",
        "ads_set": "1802624705789956",
        "app_name": "unknown",
        "new_ads_csite": "INVENTORY_UNION_SLOT_REWARDED_VIDEO",
        "unfrm_pos_l1": "穿山甲激励视频",
        "province_id": "2",
        "ads_id": "1802624651659332",
        "unfrm_pos_l2": "竖版视频",
        "request_id": "2d2afff9c393479dae5cb8f4d175c4eb",
        "city_id": "52",
        "nsc_ver_type": "6",
        "page_goods_id": "438716630122",
        "act_cdc_id": "600216",
        "apk_ver_id": "8749",
        "nsc_cdc_id": "602835",
        "dnld_exc_id": "600009",
        "poros_sign": "3aaf4e3598d763875049fce5587587aa02cf336cedb2dc260f68a4b7f7591158a76e8c570a2c7c56f46127f4f7eb8045",
        "act_exc_id": "6000150000200063",
        "is_brn_city_excluded": "1",
        "apk_exc_id": "600932",
        "dnld_ver_id": "1071",
        "ply1": "788845",
        "is_enter_dnld": "0",
        "action_ver_type": "6",
        "act_ver_id": "22345",
        "new_ver_type": "6",
        "nsc_ver_id": "21172",
        "apk_cdc_id": "6",
        "ply6": "800164",
        "brn_ver_type": "1",
        "nsc_exc_id": "602095",
        "is_sc": "1",
        "sc_cate_id": "1",
        "dnld_cdc_id": "6",
        "render_mode": "rsc",
        "hash_token": "6a181104-3f43-4a98-a387-8fa45f716789",
        "launch_id": "6a181104-3f43-4a98-a387-8fa45f716789",
        "tmp_log_id": "6a181104-3f43-4a98-a387-8fa45f716789"
    }));
```

## How to tag users of the same device with ads from the same domain in ad libraries integrated in different apps？

### Saving fingerprint information in the Android file system

They can leverage Android's file system to aid in identification by storing the logo persistently or even writing it to a unified directory once the app has gained read/write access.  For example, in two different apk's, uni.UNI81E49D5 and com.qy.androidacts.topwidgets, there is the same third-party library, ksadsdk, and in the cache folder of the corresponding apps, there is a `ksadsdk/cookie` file with exactly the same contents.

![](https://github.com/icespite/WTDetect/blob/main/images/image3.png)

### Carrying fingerprint information in requests

We discovered some third-party libraries that carry the same parameters related to device information under different apps when requesting ad content. For example, in the third-party library openadsdk we found that when it communicates with `api.utofairy.com`, the same identifier `browser_identity` exists under different apps.

+ APP1：bzjh.three.com

![](https://github.com/icespite/WTDetect/blob/main/images/bzjh.three.com.png)

+ APP2：com.bjt.qjh

![](https://github.com/icespite/WTDetect/blob/main/images/com.bjt.qjh.png)

+ APP3：com.black.taojujuvideo

![](https://github.com/icespite/WTDetect/blob/main/images/com.black.taojujuvideo.png)

# Why is Webpage Reconstruction Needed?

The purpose of reconstruction is to extract the source code of a webpage from a WebView. In the context of an app, there is no equivalent to the browser's F12 tool to save the source code. Therefore, we use Frida to hook into the WebView loading process to restore and save the source code. This means that dynamically loading content based on parameters does not affect our reconstruction process, as our goal is not to categorize webpage content.

We have compared the collected data and found that timestamps, random numbers, or differences generally appear in the URL parameters or are passed through different values via POST requests. In most cases, these differences do not cause significant changes to the file structure of the webpage; they only alter the values of certain variables in the file. We speculate that this is done to differentiate between users, so it typically does not affect our approach.

Of course, some SDKs use parameters like `pageid` to display different advertising content. We welcome changes in page content, as they correspond to different advertisements, which may lead to varying information collection behaviors. We treat each new page as new content. In practice, during our data collection process. **We collect data from the same APP at different time periods and then remove identical webpages by calculating file hashes.** We have also observed that some ad libraries show content strongly correlated with specific time points, suggesting that the ad library, upon recognizing the same device, only serves one advertisement within a certain period to increase the exposure rate of a single ad.

# Why WTDetect is more efficient than MonkeyRunner?

We evaluated WTDetect and MonkeyRunner from two dimensions. The first dimension is the click-through rate for target views. We set ImageView, VideoView, and ViewFlipper as target views because they are highly related to advertisements. The first four columns of Table 1 show the effective click-through rate for each approach for the target views. Specifically, we calculated the number of clicks \( n \) and the number of clicks on the target views \( m \) for each approach, and then used \( m/n \) to represent the click-through rate for the target views. Effective Click indicates the number of clicks \( p \) that resulted in loading an advertisement, represented by \( p/n \). In this dimension, the higher the value, the more efficient the approach.

The last column shows the average time taken by each approach to successfully load 10 third-party websites with third-party libraries. In terms of average time, lower values indicate higher efficiency.

Analyzing the experimental results, we found that MonkeyRunner performs completely random click operations and cannot efficiently locate the positions of advertisements. On the other hand, MadDroid only improves the click-through rate for the first advertisement and does not consider subsequent actions such as closing the current advertisement and switching pages to find other advertisements. Furthermore, in actual tests, MonkeyRunner and MadDroid often perform poorly when dealing with difficult-to-exit advertisements (e.g., those that disable the back button). Our approach, however, considers and optimizes for these situations.

# RQ: The Structure and Content Features of PTG (Review-B, C)

On the basis of original Table 6, we add the column of _Reference_, which reflects the literature we referred to select the existing features. Notably, _New_ in column _Reference_ means the the newly implemented features.