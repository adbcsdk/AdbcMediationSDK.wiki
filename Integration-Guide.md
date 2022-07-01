# build.gradle 설정

build.gradle 파일에 아래의 내용을 추가합니다.

(Project script)
<pre><code>allprojects {
    repositories {
        ...
        flatDir { dirs 'libs' }
        maven { url 'https://jitpack.io' }
        maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' }
    }
}</code></pre>

(Module script)
<pre><code>dependencies {
    ...
    // adid 사용을 위해 필요
    implementation 'com.google.android.gms:play-services-ads-identifier:17.0.0'

    implementation name: 'AdbcMediationSDK_v1.0', ext: 'aar'
    implementation "com.kakao.adfit:ads-base:3.12.6"
    implementation 'com.github.tpmn:suezx-android-sdk:2.1.0'

    implementation 'com.squareup.retrofit2:retrofit:2.4.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.4.0'
}</code></pre>

# Proguard 설정

<pre>-keep class com.mewc.mfdcg.fceb.op.MMF{*;}
-dontwarn com.mewc.mfdcg.fceb.op.MMF

-keep interface com.mewc.mfdcg.fceb.op.EdgeViewCallback{*;}
-dontwarn com.mewc.mfdcg.fceb.op.EdgeViewCallback

-keep class com.mewc.mfdcg.fceb.nnhd.**{*;}
-dontwarn com.mewc.mfdcg.fceb.nnhd.**

-dontwarn com.adbc.**
-keep class com.adbc.** { *; }

-dontwarn okhttp3.**
-dontwarn okio.**
-dontwarn retrofit2.**</pre>

# SDK 사용법

## Kotlin

### SDK 초기화

앱 실행 시 아래의 코드를 1회 호출하여 SDK 를 초기화합니다.

<pre>AdbcMediationSDK.init(this)</pre>

### 광고뷰 생성 및 광고 호출

광고 배너를 생성하여 원하는 위치에 add 한 후 광고 요청 메서드를 호출 합니다.

<pre>val adView = AdbcMediationAdView(this)
findViewById<LinearLayout>(R.id.wrap).addView(adView)
adView.loadAdData()</pre>

### 리스너 등록

필요한 경우 리스너를 등록하여 광고 결과를 수신합니다.

<pre>adView.setListener(object : AdListener {
    override fun onAdLoaded() {
    }
    override fun onAdFailedToLoad() {
    }
})</pre>

## Java

### SDK 초기화

앱 실행 시 아래의 코드를 1회 호출하여 SDK 를 초기화합니다.

<pre>AdbcMediationSDK.INSTANCE.init(this);</pre>

### 광고뷰 생성 및 광고 호출

광고 배너를 생성하여 원하는 위치에 add 한 후 광고 요청 메서드를 호출 합니다.

<pre>AdbcMediationAdView adView = new AdbcMediationAdView(this);
((LinearLayout) findViewById(R.id.wrap)).addView(adView);
adView.loadAdData();</pre>

### 리스너 등록

필요한 경우 리스너를 등록하여 광고 결과를 수신합니다.

<pre>adView.setListener(new AdListener() {
    @Override
    public void onAdLoaded() {
    }

    @Override
    public void onAdFailedToLoad() {
    }
});</pre>