<div dir="rtl">

# راهنمای استفاده از MagnetAd SDK در یونیتی (ویژه ناشران)

این سند راهنمای گام‌به‌گام نصب و استفاده از پکیج تبلیغاتی **MagnetAd** در پروژه‌های Unity است؛ برای نمایش آگهی **تمام‌صفحه (Interstitial)** روی **اندروید**، چه از نوع **تصویری** و چه از نوع **ویدیویی جایزه‌دار (Rewarded)**، و همچنین آگهی **بنری (Banner)**.

الگوی استفاده مانند SDKهای شناخته‌شده (AdMob / AppLovin) است: یک بار `Initialize`، سپس به‌ازای هر جایگاه یک آبجکت `InterstitialAd` بسازید، `RequestAd` کنید و وقتی آماده شد `Show` بزنید.

> جایزه‌دار بودن یا نبودن هر جایگاه را خودتان در پنل ناشر مشخص می‌کنید. تبلیغ تمام‌صفحهٔ معمولی می‌تواند تصویر، ویدئو یا HTML5 باشد؛ کد بارگذاری و نمایش هر سه یکی است. جایگاه جایزه‌دار از ویدئو استفاده می‌کند.

---

## فهرست

1. [معرفی کوتاه](#۱-معرفی-کوتاه)
2. [پیش‌نیازها](#۲-پیشنیازها)
3. [گام ۱ — نصب پکیج](#گام-۱--نصب-پکیج)
4. [گام ۲ — وابستگی‌های Gradle (مهم‌ترین گام)](#گام-۲--وابستگیهای-gradle)
5. [گام ۳ — تنظیمات پروژه (اندروید)](#گام-۳--تنظیمات-پروژه-اندروید)
6. [گام ۴ — دریافت شناسه‌ها](#گام-۴--دریافت-شناسهها)
7. [گام ۵ — نوشتن کد یکپارچه‌سازی](#گام-۵--نوشتن-کد-یکپارچهسازی)
8. [گام ۶ — چرخهٔ عمر آگهی و رویدادها](#گام-۶--چرخهٔ-عمر-آگهی-و-رویدادها)
9. [گام ۷ — آگهی ویدیویی، صدا و جایزه](#گام-۷--آگهی-ویدیویی-صدا-و-جایزه)
10. [گام ۸ — آگهی بنری](#گام-۸--آگهی-بنری)
11. [آزمایش روی دستگاه](#آزمایش-روی-دستگاه)
12. [مرجع کامل API](#مرجع-کامل-api)
13. [کدهای خطا](#کدهای-خطا)
14. [عیب‌یابی مشکلات رایج](#عیبیابی-مشکلات-رایج)
15. [محدودیت‌ها](#محدودیتها)

---

## ۱. معرفی کوتاه

- نوع آگهی: **تمام‌صفحه (Interstitial)**، تصویری، ویدئویی یا HTML5. ویدیوهای جایزه‌دار وقتی کاربر به اندازهٔ کافی تماشا کند، **جایزه (Reward)** می‌دهند ([گام ۷](#گام-۷--آگهی-ویدیویی-صدا-و-جایزه)).
- آگهی **بنری (Banner)**: نواری بالا یا پایین صفحه که خودش آگهی را تازه می‌کند ([گام ۸](#گام-۸--آگهی-بنری)).
- پلتفرم: فقط **اندروید**.
- چند وابستگی استاندارد Gradle باید به بیلد شما اضافه شود ([گام ۲](#گام-۲--وابستگیهای-gradle)).
- بدون هیچ مجوز خطرناک و بدون دیالوگ درخواست دسترسی از کاربر. مجوز `INTERNET` و سایر تنظیمات لازم به‌صورت خودکار در مانیفست برنامهٔ شما ادغام (merge) می‌شوند — **نیازی به ویرایش دستی مانیفست نیست.**
- تمام متدها **غیرمسدودکننده (non-blocking)** هستند و حلقهٔ بازی شما را متوقف نمی‌کنند. هیچ متدی برای کد شما exception ایجاد نمی‌کند؛ خطاها همیشه از کانال رویدادها گزارش می‌شوند.
- همهٔ رویدادها روی **main thread یونیتی** اجرا می‌شوند — می‌توانید مستقیم از داخل آن‌ها با UI و آبجکت‌های Unity کار کنید.
- نمایش آگهی فقط در **بیلد اندروید** انجام می‌شود. در حالت Play داخل Editor، فراخوانی‌ها بی‌اثرند و با یک هشدار در Console، از کانال خطای معمول ناموفق برمی‌گردند — برای آزمایش واقعی، روی دستگاه بیلد بگیرید.

---

## ۲. پیش‌نیازها

<div dir="ltr">

| مورد | مقدار |
|------|-------|
| نسخهٔ Unity | **2021.3 LTS** تا **Unity 6** |
| حداقل API اندروید (minSdk) | **21** |
| Scripting Backend | **IL2CPP** |
| Target Architectures | شامل **ARM64** |
| سیستم بیلد | **Gradle** (پیش‌فرض Unity) |

</div>

مجوز و تنظیماتی که به‌صورت خودکار به برنامهٔ شما اضافه می‌شوند (نیازی به کار دستی نیست):

<div dir="ltr">

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="com.google.android.gms.permission.AD_ID" />
<queries> <!-- Myket / Cafe Bazaar / Google Play --> </queries>
```

</div>

هیچ‌کدام از این مجوزها **dangerous** نیستند و هیچ دیالوگ درخواست دسترسی به کاربر نشان داده نمی‌شود.

> **‏`AD_ID` و فرم Data safety:** مجوز `com.google.android.gms.permission.AD_ID` به مانیفست شما اضافه می‌شود. اگر برنامه‌تان را در **Google Play** منتشر می‌کنید، باید این مورد را در فرم *Data safety* اعلام کنید. اگر برنامهٔ شما مخاطب کودک دارد و نباید این مجوز را داشته باشد، می‌توانید آن را در مانیفست خودتان حذف کنید:
>
> <div dir="ltr">
>
> ```xml
> <uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove" />
> ```
>
> </div>
>
> در این حالت هم SDK کار می‌کند؛ فقط دقت کنید وابستگی `play-services-ads-identifier` را همچنان باید اضافه کنید ([گام ۲](#گام-۲--وابستگیهای-gradle))، وگرنه برنامه کرش می‌کند.

> **‏ProGuard/R8:** اگر Minify را در Publishing Settings روشن کرده‌اید، هیچ قانون دستی لازم نیست.

---

## گام ۱ — نصب پکیج

پکیج را از فایل `.unitypackage` نصب کنید.

1. صفحهٔ Releases را باز کنید و جدیدترین فایل `MagnetAd-X.Y.Z.unitypackage` را دانلود کنید:

<div dir="ltr">

```
https://github.com/MagnetAds/magad-unity-package/releases
```

</div>

2. در یونیتی، فایل را از مسیر `Assets → Import Package → Custom Package…` ایمپورت کنید و همهٔ فایل‌ها را انتخاب‌شده نگه دارید.

> - **به‌روزرسانی:** اول پوشهٔ قدیمی `Assets/MagnetAd` را پاک کنید و بعد فایل جدید را ایمپورت کنید تا فایل‌های قدیمی و جدید با هم مخلوط نشوند.
> - نصب با Git URL در Package Manager ممکن نیست؛ مخزن انتشار فقط فایل `.unitypackage` و راهنماها را دارد، نه پکیج UPM.

> **توجه:** namespace پکیج `MagnetAdSDK` است و کلاس اصلی `MagnetAd`. در کد خود حتماً `using MagnetAdSDK;` بنویسید.

---

## گام ۲ — وابستگی‌های Gradle

**این مهم‌ترین گام راه‌اندازی است.** کتابخانه‌های استانداردی که SDK در زمان اجرا لازم دارد باید توسط Gradle دانلود شوند. اگر این گام را انجام ندهید، برنامه هنگام `Initialize` با خطای `NoClassDefFoundError` کرش می‌کند.

دو روش وجود دارد؛ **فقط یکی** را انجام دهید:

### روش الف) External Dependency Manager (EDM4U)

اگر در پروژهٔ خود [EDM4U](https://github.com/googlesamples/unity-jar-resolver) دارید (همراه اکثر SDKهای گوگل/فایربیس نصب می‌شود)، وابستگی‌ها از فایل `Editor/MagnetAdDependencies.xml` خوانده می‌شوند. پس از نصب یا به‌روزرسانی SDK، از مسیر `Assets → External Dependency Manager → Android Resolver → Force Resolve` وابستگی‌ها را دوباره Resolve کنید.

### روش ب) افزودن دستی به mainTemplate.gradle

1. در `Project Settings → Player → Android → Publishing Settings` گزینهٔ **Custom Main Gradle Template** را فعال کنید تا فایل `Assets/Plugins/Android/mainTemplate.gradle` ساخته شود.
2. خطوط زیر را داخل بلوک `dependencies` (قبل از `**DEPS**`) اضافه کنید:

<div dir="ltr">

```gradle
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.0.21'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1'
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    implementation 'org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.1'
    implementation 'org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.8.1'
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0'
**DEPS**}
```

</div>

> - اگر SDK دیگری همین کتابخانه‌ها را اضافه می‌کند، نسخه‌های نهایی زمان اجرا را بررسی کنید. قواعدی مانند `force` و `strictly` می‌توانند انتخاب نسخه را تغییر دهند. فایل‌های خام jar/aar در `Plugins/Android` هم ممکن است تداخل ایجاد کنند؛ بخش [عیب‌یابی](#عیبیابی-مشکلات-رایج) را ببینید.
> - برای دانلود این کتابخانه‌ها، ماشین بیلد باید به `google()`/`mavenCentral()` (یا میرورهایی مثل `maven.myket.ir`) دسترسی داشته باشد.
> - **وابستگی `play-services-ads-identifier` در زمان اجرا الزامی است**؛ حتی اگر مجوز `AD_ID` را از مانیفست حذف می‌کنید. حذف کتابخانه می‌تواند هنگام درخواست آگهی باعث `NoClassDefFoundError` شود. اگر مخزن گوگل در دسترس نیست، این کتابخانه و وابستگی‌هایش را از میرور `https://maven.myket.ir/` بگیرید و آن را **قبل از** `google()` قرار دهید.
> - **برای وابستگی‌های این نسخه، compileSdk برابر با ۳۴ یا بالاتر لازم است.** در Unity یک Target API Level نصب‌شدهٔ حداقل ۳۴ و ابزار build سازگار با آن انتخاب کنید. اگر پروژه هنوز با API 33 کامپایل می‌شود، پیش از ارتقای پکیج باید تنظیمات build را به‌روز کنید.

پکیج `1.5.3` تبلیغ تمام‌صفحهٔ تصویری، ویدئویی و HTML5 را با همان API کلاس `InterstitialAd` نمایش می‌دهد. برای HTML5 به API یا وابستگی جداگانه‌ای در Unity نیاز ندارید. جایگاه‌های جایزه‌دار از ویدئو استفاده می‌کنند؛ جایزه را فقط در `OnRewarded` بدهید.

### بررسی نسخه‌های Serialization

در ترکیب آزمایش‌شده، **JSON و Core هر دو روی نسخهٔ `1.8.1` هستند**. ترکیب JSON نسخهٔ `1.8.1` با Core قدیمی‌تر می‌تواند هنگام پردازش پاسخ آگهی باعث `AbstractMethodError` شود.

در صورت بروز این خطا، از پروژه خروجی Android Gradle بگیرید و دستور زیر را از ریشهٔ آن اجرا کنید:

<div dir="ltr">

```shell
./gradlew :launcher:dependencyInsight --dependency kotlinx-serialization --configuration releaseRuntimeClasspath
```

</div>

در ویندوز از `gradlew.bat` استفاده کنید. نام ماژول و configuration را با خروجی پروژه و بیلد دارای خطا هماهنگ کنید. نسخه‌های انتخاب‌شدهٔ `kotlinx-serialization-json-jvm` و `kotlinx-serialization-core-jvm` را بررسی کنید. قواعد `force` و `strictly`، جایگزینی وابستگی‌ها و فایل‌های خام این کتابخانه‌ها را هم بررسی کنید. Core و JSON را با نسخه‌های آزمایش‌شدهٔ بالا هماهنگ کنید. اگر SDK دیگری نسخه‌های جدیدتر می‌خواهد، سازگاری آن ترکیب را بررسی کنید و نسخهٔ قدیمی‌تر را تحمیل نکنید.

---

## گام ۳ — تنظیمات پروژه (اندروید)

### ۳-۱) سوییچ به پلتفرم اندروید

‏`File → Build Settings → Android → Switch Platform`

### ۳-۲) مانیفست

نیازی به افزودن دستی چیزی به مانیفست نیست — همهٔ تنظیمات لازم به‌صورت خودکار در بیلد ادغام می‌شوند.

### ۳-۳) ورودی و EventSystem

آگهی به‌صورت بومی (native) نمایش داده می‌شود و به uGUI، EventSystem یا تنظیمات Input یونیتی **هیچ وابستگی‌ای ندارد**.

---

## گام ۴ — دریافت شناسه‌ها

از پنل ناشر MagnetAd دو شناسه دریافت می‌کنید:

- ‏**App Id** (شناسهٔ Property شما) — در متد `MagnetAd.Initialize` استفاده می‌شود.
- ‏**Placement Id** (شناسهٔ جایگاه آگهی) — در سازندهٔ `InterstitialAd` یا `BannerAd` استفاده می‌شود. بنر به جایگاه بنری جداگانه نیاز دارد.

هر جایگاه را هنگام ساختن در پنل، معمولی یا جایزه‌دار تعریف می‌کنید، پس از قبل می‌دانید شناسه‌ای که در کد گذاشته‌اید از کدام نوع است. جایگاه جایزه‌دار را فقط جایی بگذارید که واقعاً به کاربر جایزه می‌دهید.

---

## گام ۵ — نوشتن کد یکپارچه‌سازی

یک اسکریپت بسازید (مثلاً `AdsManager.cs`) و آن را روی یک GameObject در صحنه بگذارید. الگو: **یک آبجکت `InterstitialAd` برای هر جایگاه بسازید، در رویدادهای همان آبجکت subscribe کنید، `RequestAd` و سپس `Show`.**

<div dir="ltr">

```csharp
using UnityEngine;
using MagnetAdSDK;

public class AdsManager : MonoBehaviour
{
    [SerializeField] private string appId       = "YOUR-APP-ID";
    [SerializeField] private string placementId = "YOUR-PLACEMENT-ID";

    private InterstitialAd _interstitial;

    void Start()
    {
        MagnetAd.Initialize(appId, success =>
        {
            if (!success) { Debug.LogWarning("MagnetAd init failed"); return; }
            LoadAd();
        });
    }

    void LoadAd()
    {
        if (_interstitial == null)
        {
            _interstitial = new InterstitialAd(placementId);
            _interstitial.OnAdLoaded       += () => Debug.Log("Ad ready.");
            _interstitial.OnAdFailedToLoad += err => Debug.LogWarning($"Load failed: {err.Code}");
            _interstitial.OnAdShown        += () => Time.timeScale = 0f;
            _interstitial.OnAdClicked      += () => Debug.Log("Ad clicked");
            _interstitial.OnRewarded       += () => Debug.Log("Reward earned");
            _interstitial.OnAdDismissed    += () =>
            {
                Time.timeScale = 1f;
                LoadAd();
            };
            _interstitial.OnAdFailedToShow += err =>
            {
                Time.timeScale = 1f;
                Debug.LogWarning($"Show failed: {err.Code}");
                LoadAd();
            };
        }

        _interstitial.RequestAd();
    }

    public void ShowAdNow()
    {
        if (_interstitial != null && _interstitial.IsLoaded)
            _interstitial.Show();
        else
            LoadAd();
    }

    void OnDestroy()
    {
        _interstitial?.Destroy();
        _interstitial = null;
    }
}
```

</div>

توضیح کوتاه هر بخش:

- ‏`Start` — یک بار `Initialize` می‌کند و بعد از موفقیت، اولین آگهی را پیش‌بارگذاری می‌کند.
- ‏`LoadAd` — آبجکت آگهی را فقط یک بار می‌سازد (برای کل نشست کافی است)، رویدادها را وصل می‌کند و `RequestAd` می‌زند. در `OnAdShown` بازی متوقف و در `OnAdDismissed` و `OnAdFailedToShow` دوباره اجرا می‌شود.
- ‏`ShowAdNow` — این متد را به رویداد مناسب بازی خود وصل کنید (مثلاً پایان مرحله). اگر آگهی آماده نباشد، یکی درخواست می‌دهد.
- ‏`OnDestroy` — منابع را آزاد می‌کند.

در جایگاه جایزه‌دار، پیام `OnRewarded` را با کد اعطای جایزه در بازی خودتان جایگزین کنید.

### نکات کلیدی

- **رویدادها به آبجکت تعلق دارند:** روی هر نمونهٔ `InterstitialAd` جداگانه subscribe می‌کنید و با `Destroy` همان نمونه همه‌چیز آزاد می‌شود.
- **هر نمایش، آگهی را مصرف می‌کند:** بعد از هر `Show` موفق (رویداد `OnAdDismissed`) برای نمایش بعدی دوباره `RequestAd` بزنید.
- ‏**`Destroy` را فراموش نکنید:** در `OnDestroy` مالکِ آگهی، متد `Destroy()` را صدا بزنید تا منابع آزاد شوند. کلاس `IDisposable` هم هست (قابل استفاده با `using`). اگر فراموش شود، SDK هنگام جمع‌آوری آبجکت یک هشدار در Console چاپ می‌کند.
- **اگر هنگام `Destroy` آگهی روی صفحه باشد:** رویداد `OnAdDismissed` باز هم صادر می‌شود. پس اگر بازی را در `OnAdShown` متوقف کرده باشید، حتی با تعویض صحنه در وسط نمایش آگهی، بازی از حالت توقف خارج می‌شود.
- **پیش‌بارگذاری:** آگهی را زودتر، پس از `Initialize` موفق یا پس از بسته‌شدن آگهی قبلی، درخواست کنید. آگهی ممکن است منقضی شود؛ مدت اعتبار ثابتی فرض نکنید. پیش از `Show()` مقدار `IsLoaded` را بررسی کنید و در صورت دریافت `AD_EXPIRED` از `OnAdFailedToShow`، با `RequestAd()` آگهی تازه بگیرید.

---

## گام ۶ — چرخهٔ عمر آگهی و رویدادها

ترتیب معمولِ رخدادها:

<div dir="ltr">

```
MagnetAd.Initialize(appId, onComplete)
        │
        └─►  onComplete(true/false)          + رویداد MagnetAd.OnInitializationComplete

new InterstitialAd(placementId)  →  RequestAd()
        │
        ├─►  OnAdLoading                     (درخواست شروع شد)
        ├─►  OnAdLoaded                      ✅ آماده (IsLoaded = true)
        └─►  OnAdFailedToLoad(err)           ❌

Show()
        │
        ├─►  OnAdShown                       (آگهی روی صفحه آمد)
        │         ├─►  OnAdClicked  ─────►  OnAdDismissed
        │         │                          (کلیک، مارکت/مرورگر را باز و آگهی را می‌بندد)
        │         ├─►  OnRewarded            (فقط ویدیوی جایزه‌دار: تماشای کافی ویدیو)
        │         └─►  OnAdDismissed         (کاربر با دکمهٔ ✕ آگهی را بست)
        │
        └─►  OnAdFailedToShow(err)           (AD_NOT_READY / AD_EXPIRED / VIDEO_TIMEOUT / …)
```

</div>

| رویداد | نوع | توضیح |
|--------|-----|-------|
| <span dir="ltr">`MagnetAd.OnInitializationComplete`</span> | <span dir="ltr">`Action<bool>`</span> | <span dir="rtl">پس از پایان `Initialize`، همراه نتیجه صادر می‌شود (علاوه بر کال‌بک خود متد). اگر بعد از پایان `Initialize` هم subscribe کنید، نتیجه را در فریم بعد دریافت می‌کنید؛ پس ترتیب فراخوانی برایتان مهم نیست. هندلرها بعد از صدور رویداد آزاد می‌شوند.</span> |
| <span dir="ltr">`OnAdLoading`</span> | <span dir="ltr">`Action`</span> | <span dir="rtl">درخواست آگهی آغاز شد.</span> |
| <span dir="ltr">`OnAdLoaded`</span> | <span dir="ltr">`Action`</span> | <span dir="rtl">محتوای آگهی آماده شد؛ `IsLoaded` برابر true می‌شود.</span> |
| <span dir="ltr">`OnAdFailedToLoad`</span> | <span dir="ltr">`Action<AdError>`</span> | <span dir="rtl">درخواست آگهی ناموفق بود (شبکه/سرور/دانلود تصویر یا ویدیو).</span> |
| <span dir="ltr">`OnAdShown`</span> | <span dir="ltr">`Action`</span> | <span dir="rtl">آگهی نمایش داده شد.</span> |
| <span dir="ltr">`OnAdClicked`</span> | <span dir="ltr">`Action`</span> | <span dir="rtl">کاربر روی آگهی زد (هر آگهی یک بار). بلافاصله پس از آن `OnAdDismissed` هم صادر می‌شود.</span> |
| <span dir="ltr">`OnAdDismissed`</span> | <span dir="ltr">`Action`</span> | <span dir="rtl">آگهی بسته شد (با دکمهٔ ✕ یا در پی یک کلیک).</span> |
| <span dir="ltr">`OnAdFailedToShow`</span> | <span dir="ltr">`Action<AdError>`</span> | <span dir="rtl">نمایش ممکن نشد؛ مثلاً آگهی آماده نبود، منقضی شده بود یا تصویر نمایش داده نشد.</span> |
| <span dir="ltr">`OnRewarded`</span> | <span dir="ltr">`Action`</span> | <span dir="rtl">فقط برای ویدیوی جایزه‌دار: کاربر ویدیو را به اندازهٔ کافی دید. در هر نمایش فقط یک بار صادر می‌شود و برای آگهی تصویری یا HTML5 صادر نمی‌شود. جزئیات در [گام ۷](#گام-۷--آگهی-ویدیویی-صدا-و-جایزه).</span> |

> **دو نکتهٔ مهم دربارهٔ ترتیب رویدادها:**
> - **کلیک، تبلیغ تمام‌صفحه، از جمله HTML5 را می‌بندد.** پس از `OnAdClicked` همیشه `OnAdDismissed` هم می‌آید؛ پس اگر بازی را در `OnAdShown` متوقف می‌کنید، ادامهٔ آن در `OnAdDismissed` برای هر دو مسیر (بستن دستی و کلیک) درست کار می‌کند.
> - **اگر تصویر آگهی پس از باز شدن رندر نشود**، آگهی بسته می‌شود و فقط `OnAdFailedToShow` با کد `ASSET_LOAD_FAILED` صادر می‌شود — در این حالت `OnAdDismissed` نمی‌آید. بنابراین اگر بازی را متوقف کرده‌اید، حتماً در `OnAdFailedToShow` هم آن را از سرگیری کنید (نمونه‌کد همین کار را می‌کند).

---

## گام ۷ — آگهی ویدیویی، صدا و جایزه

آگهی هر درخواست ممکن است تصویری باشد یا ویدیویی. کد شما برای هر دو یکسان است: همان `RequestAd` و همان `Show`. تفاوت فقط در دو چیز است — **صدا** و **جایزه**.

کنترل‌های `MagnetAd.VideoVolume` و `MagnetAd.VideoMuted` روی صدای ویدئو و HTML5 اعمال می‌شوند. HTML5 فقط برای تبلیغ تمام‌صفحهٔ معمولی است و جایزه نمی‌دهد.

### ۷-۱) کنترل صدای ویدیو

بیشتر بازی‌ها خودشان یک تنظیم صدا دارند و بد است که آگهی ویدیویی این تنظیم را نادیده بگیرد. دو پراپرتی روی کلاس `MagnetAd` این کار را انجام می‌دهند:

<div dir="ltr">

```csharp
MagnetAd.VideoVolume = 0.5f;   // عددی بین 0f (بی‌صدا) و 1f (بلندترین)، پیش‌فرض 1f
MagnetAd.VideoMuted  = true;   // بی‌صدا کردن بدون از دست دادن مقدار VideoVolume
```

</div>

- هر دو را می‌توانید **قبل از** `Initialize` تنظیم کنید تا همان اولین ویدیو با صدای درست شروع شود، یا **هر زمان بعد از آن** — حتی وقتی ویدیو روی صفحه در حال پخش است؛ تغییر بلافاصله اعمال می‌شود.
- ‏`VideoMuted` مقدار `VideoVolume` را پاک نمی‌کند. وقتی دوباره `false` شود، صدا به همان سطح قبلی برمی‌گردد. برای دکمهٔ بی‌صدای بازی، همین `VideoMuted` گزینهٔ درست است.
- مقادیر خارج از بازهٔ `0f..1f` به‌طور خودکار به همان بازه محدود می‌شوند.

### ۷-۲) تشخیص آگهی جایزه‌دار

نوع هر جایگاه را خودتان هنگام ساختن آن در پنل ناشر انتخاب کرده‌اید، پس از قبل می‌دانید شناسه‌ای که در کد گذاشته‌اید مربوط به جایگاه جایزه‌دار (Rewarded) است یا تمام‌صفحهٔ ساده (Interstitial). ساده‌ترین کار این است که بر همان اساس کد بنویسید: برای جایگاه جایزه‌دار هندلر جایزه بگذارید و برای جایگاه ساده لازم نیست.

اگر لازم شد در زمان اجرا هم مطمئن شوید، پس از `OnAdLoaded` مقدار `PlacementType` همین را به شما می‌گوید:

<div dir="ltr">

```csharp
_interstitial.OnAdLoaded += () =>
{
    if (_interstitial.PlacementType == PlacementType.REWARDED)
        ShowRewardPromiseDialog();   // «این ویدیو را کامل ببین و ۵۰ سکه بگیر»
};
```

</div>

مقدار `PlacementType` تا قبل از بارگذاری آگهی `UNKNOWN` است و پس از آن یکی از `INTERSTITIAL` یا `REWARDED`.

### ۷-۳) دریافت جایزه

وقتی کاربر ویدیو را **به اندازهٔ کافی** ببیند، رویداد `OnRewarded` یک بار روی همان آبجکت آگهی صادر می‌شود:

<div dir="ltr">

```csharp
_interstitial.OnRewarded += () => GrantCoins(50);
```

</div>

> جایزه را فقط در `OnRewarded` بدهید.

> این رویداد را **هم‌زمان با بقیهٔ رویدادها** و پیش از `RequestAd` وصل کنید. اگر هندلری وصل نباشد، آن جایزه از دست می‌رود؛ SDK آن را برای بعد نگه نمی‌دارد.

> اگر اعطای جایزه برای شما حساس است، آن را روی سرور خودتان هم ثبت کنید.

### ۷-۴) نکات نمایش ویدیو

- کاربر می‌تواند ویدیوی جایزه‌دار را پیش از تماشای کافی ببندد. در این حالت `OnRewarded` صادر نمی‌شود و فقط `OnAdDismissed` را دریافت می‌کنید؛ پس جایزه ندهید.
- اگر ویدیو پخش نشود، SDK خودش آگهی را می‌بندد و `OnAdFailedToShow` صادر می‌کند تا بازی شما معطل نماند.

---

## گام ۸ — آگهی بنری

بنر نواری است که بالا یا پایین صفحه، روی بازی شما قرار می‌گیرد. آن را یک بار می‌سازید و یک بار `LoadAd` را صدا می‌زنید. از آن به بعد کار با SDK است: آگهی را طبق زمان‌بندی پنل تازه می‌کند و نمایش (Impression) را فقط وقتی می‌شمارد که بنر واقعاً دیده شود.

<div dir="ltr">

```csharp
using UnityEngine;
using MagnetAdSDK;

public class BannerManager : MonoBehaviour
{
    [SerializeField] private string appId             = "YOUR-APP-ID";
    [SerializeField] private string bannerPlacementId = "YOUR-BANNER-PLACEMENT-ID";

    private BannerAd _banner;

    void Start()
    {
        MagnetAd.Initialize(appId, success =>
        {
            if (!success) { Debug.LogWarning("MagnetAd init failed"); return; }

            _banner = new BannerAd(bannerPlacementId, BannerPosition.BOTTOM);
            _banner.OnAdLoaded       += () => Debug.Log("Banner loaded");
            _banner.OnAdFailedToLoad += err => Debug.LogWarning($"Banner failed: {err.Code}");
            _banner.OnAdClicked      += () => Debug.Log("Banner clicked");
            _banner.LoadAd();
        });
    }

    void OnDestroy()
    {
        _banner?.Destroy();
        _banner = null;
    }
}
```

</div>

## چیدمان بنر

با `HeightPx` و رویداد `OnAdHeightChanged(int)` فضای بنر را داخل `Screen.safeArea` کنار بگذارید. ارتفاع برحسب پیکسل دستگاه است، حاشیهٔ نوارهای سیستم و بریدگی صفحه را شامل نمی‌شود و تا پیش از اندازه‌گیری `-1` است. پیکسل را با در نظر گرفتن مقیاس Canvas به واحد چیدمان تبدیل کنید و پس از چرخش صفحه فاصله را به‌روز کنید. `Hide()` آخرین ارتفاع را نگه می‌دارد؛ هنگام پنهان کردن یا حذف بنر، فضای رزروشده را آزاد کنید. `IsVisible` وضعیت درخواستی نمایش را نشان می‌دهد و نشانهٔ بارگذاری یا ثبت نمایش نیست.

### ۸-۱) اندازه و جایگاه

- بنر تمام عرض صفحه را می‌گیرد. ارتفاعش را SDK از روی همین عرض حساب می‌کند: بین **۵۰** تا **۹۰** dp، و هیچ‌وقت بیشتر از ۱۵ درصد ارتفاع صفحه نمی‌شود. اندازه را نمی‌توانید خودتان تعیین کنید.
- جایگاه بنر یک بار در سازنده انتخاب می‌شود: `BannerPosition.TOP` یا `BannerPosition.BOTTOM` (پیش‌فرض).
- بنر **روی** بازی رسم می‌شود و هر چیزی را که زیرش باشد می‌پوشاند. دکمه‌ها و UI مهم را در آن نوار نگذارید. SDK خودش بنر را از ناچ و نوارهای سیستم دور نگه می‌دارد.
- بنر جزو صحنه نیست. با عوض شدن صحنه روی صفحه می‌ماند تا وقتی `Hide()` یا `Destroy()` را صدا بزنید.

### ۸-۲) نمایش، پنهان کردن و تازه‌سازی

- ‏`Hide()` بنر را بدون از بین بردن از صفحه برمی‌دارد و `Show()` آن را برمی‌گرداند. مثلاً وسط بازی یا وقتی آگهی تمام‌صفحه روی صفحه است از آن استفاده کنید.
- بارگذاری‌های بعدی را SDK مدیریت می‌کند؛ برای بنر تایمر بارگذاری جداگانه نسازید.
- با `PauseAutoRefresh()` و `ResumeAutoRefresh()` می‌توانید تازه‌سازی را خودتان متوقف و دوباره روشن کنید.
- پس از راه‌اندازی موفق، `LoadAd()` را فقط یک بار صدا بزنید. در رویداد شکست بارگذاری دوباره آن را فراخوانی نکنید و تایمر تلاش مجدد نسازید. در صورت دریافت `THROTTLED`، درخواست دستی را متوقف کنید و بنر فعلی را نگه دارید.

### ۸-۳) رویدادهای بنر

| رویداد | زمان صدور |
|--------|-----------|
| <span dir="ltr">`OnAdLoaded`</span> | <span dir="rtl">آگهی تازه روی بنر آمد. با **هر** آگهی تازه‌ای که تازه‌سازی بیاورد دوباره صادر می‌شود.</span> |
| <span dir="ltr">`OnAdFailedToLoad`</span> | <span dir="rtl">بارگذاری یا تازه‌سازی آگهی نگرفت. ممکن است چند بار صادر شود، چون SDK مدام دوباره تلاش می‌کند.</span> |
| <span dir="ltr">`OnAdImpression`</span> | <span dir="rtl">آگهی فعلی به اندازهٔ کافی دیده شد و نمایش آن شمرده شد.</span> |
| <span dir="ltr">`OnAdClicked`</span> | <span dir="rtl">کاربر روی بنر زد. کلیک مقصد آگهی را باز می‌کند و بنر را **نمی‌بندد**.</span> |
| <span dir="ltr">`OnAdHeightChanged(int)`</span> | <span dir="rtl">ارتفاع اندازه‌گیری‌شدهٔ بنر برحسب پیکسل دستگاه تغییر کرد. فضای کنارگذاشته‌شده برای بنر را به‌روز کنید.</span> |

> برخلاف `InterstitialAd`، بنر با یک نتیجه تمام نمی‌شود و مدام بارگذاری می‌کند. پس بعد از خطا لازم نیست دوباره `LoadAd` را صدا بزنید.

> - **اگر تازه‌سازی ناموفق باشد،** آگهی فعلی روی صفحه می‌ماند.
> - ‏`LoadAd` را بعد از موفقیت `Initialize` صدا بزنید. اگر زودتر صدا بزنید، `OnAdFailedToLoad` با کد `NOT_INITIALIZED` می‌گیرید و SDK خودش دوباره تلاش می‌کند.
> - هر وقت دیگر به بنر نیاز ندارید `Destroy()` را صدا بزنید. این متد بنر را از صفحه برمی‌دارد و همهٔ کارهایش را متوقف می‌کند.

---

## آزمایش روی دستگاه

آزمایش SDK فقط روی **دستگاه اندرویدی** ممکن است: یک بیلد اندروید بگیرید و کل مسیر — `Initialize`، درخواست آگهی و نمایش — را روی دستگاه بررسی کنید.

- در حالت Play داخل Editor هیچ ارتباط شبکه‌ای برقرار نمی‌شود؛ پیام `[MagnetAd] Ads are only available in Android builds.` در Console چاپ می‌شود، `Initialize` با `false` برمی‌گردد و `RequestAd`/`Show` از طریق رویدادهای خطا ناموفق می‌شوند.
- پیام‌های سمت یونیتی با پیشوند `[MagnetAd]` در Console و logcat دیده می‌شوند.

> مقدار `MagnetAd.GetSDKVersion()` در Editor برابر `"unsupported"` است.

---

## مرجع کامل API

<div dir="ltr">

```csharp
namespace MagnetAdSDK
{
    public static class MagnetAd
    {
        public const string Version;                       // package version
        public const long DefaultInitTimeoutMs;            // 30000
        public static bool IsInitialized();
        public static string GetSDKVersion();              // "unsupported" in the Editor
        public static event Action<bool> OnInitializationComplete;

        public static void Initialize(string appId, Action<bool> onComplete = null);
        public static void Initialize(string appId, bool debugMode,
                                      Action<bool> onComplete = null);
        public static void Initialize(string appId, bool debugMode, long timeoutMs,
                                      Action<bool> onComplete = null);

        public static float VideoVolume { get; set; }      // 0f..1f, default 1f
        public static bool VideoMuted { get; set; }

        public static void ClearCache();                   // clears the cached ads and images
        public static void Shutdown();                     // called automatically when the app quits
    }

    public sealed class InterstitialAd : IDisposable
    {
        public const long DefaultRequestTimeoutMs;         // 30000

        public InterstitialAd(string placementId);         // never throws
        public string PlacementId { get; }
        public PlacementType PlacementType { get; }        // UNKNOWN until an ad is loaded
        public AdState State { get; }                      // IDLE / LOADING / LOADED / SHOWING / DESTROYED
        public bool IsLoaded { get; }                      // an ad is ready to show
        public bool IsLoading { get; }                     // a request is in progress

        public event Action OnAdLoading;
        public event Action OnAdLoaded;
        public event Action<AdError> OnAdFailedToLoad;
        public event Action OnAdShown;
        public event Action OnAdClicked;
        public event Action OnAdDismissed;
        public event Action<AdError> OnAdFailedToShow;
        public event Action OnRewarded;                    // video ads only

        public void RequestAd();                  // requests and preloads an ad
        public void RequestAd(long timeoutMs);    // same, with your own timeout
        public void Show();                       // shows the loaded ad
        public void Destroy();                    // releases the ad; safe to call more than once
    }

    public sealed class BannerAd : IDisposable
    {
        public BannerAd(string placementId,
                        BannerPosition position = BannerPosition.BOTTOM);   // never throws
        public string PlacementId { get; }
        public BannerPosition Position { get; }
        public int HeightPx { get; }              // -1 until native measurement; excludes insets
        public event Action<int> OnAdHeightChanged; // Unity main thread; height in native pixels
        public bool IsVisible { get; }                     // false after Hide(), true after Show()

        public event Action OnAdLoaded;                    // again for every refreshed ad
        public event Action<AdError> OnAdFailedToLoad;
        public event Action OnAdImpression;
        public event Action OnAdClicked;

        public void LoadAd();                     // starts the banner; it refreshes by itself after that
        public void Show();
        public void Hide();                       // takes the banner off the screen
        public void PauseAutoRefresh();
        public void ResumeAutoRefresh();
        public void Destroy();                    // removes the banner; safe to call more than once
    }

    public sealed class AdError
    {
        public string Code { get; }      // one of the AdErrorCode values
        public string Message { get; }
    }

    public enum AdState { IDLE, LOADING, LOADED, SHOWING, DESTROYED }

    public enum PlacementType { UNKNOWN, INTERSTITIAL, REWARDED, BANNER }

    public enum BannerPosition { TOP, BOTTOM }

    public static class AdErrorCode { /* the constants listed below */ }
}
```

</div>

| متد | توضیح |
|-----|-------|
| <span dir="ltr">`MagnetAd.Initialize(appId, cb)`</span> | <span dir="rtl">غیرمسدودکننده. در پس‌زمینه با سرور ارتباط برقرار می‌کند و نتیجه را با `bool` برمی‌گرداند. کال‌بک همیشه صدا زده می‌شود و هیچ‌وقت بی‌پاسخ نمی‌ماند. فراخوانی دوباره نتیجهٔ قبلی را برمی‌گرداند و راه‌اندازی تازه‌ای شروع نمی‌کند. شکست راه‌اندازی را مدیریت کنید و حلقهٔ تلاش مجدد نسازید.</span> |
| <span dir="ltr">`RequestAd()`</span> | <span dir="rtl">غیرمسدودکننده. نتیجه همیشه از طریق `OnAdLoaded` یا `OnAdFailedToLoad` می‌آید. اگر درخواستی در جریان باشد، فراخوانی دوباره نادیده گرفته می‌شود (درخواست دوم به سرور نمی‌رود) و یک هشدار در Console چاپ می‌شود.</span> |
| <span dir="ltr">`Show()`</span> | <span dir="rtl">آگهیِ از پیش بارگذاری‌شده را نمایش می‌دهد. اگر آگهی آماده نباشد `OnAdFailedToShow(AD_NOT_READY)` صادر می‌شود.</span> |
| <span dir="ltr">`Destroy()`</span> | <span dir="rtl">منابع آگهی را آزاد می‌کند. پس از آن، نمونه غیرقابل استفاده است. اگر هنگام صدا زدنش آگهی روی صفحه باشد، `OnAdDismissed` هم صادر می‌شود تا بازیِ متوقف‌شده حتماً از سر گرفته شود.</span> |
| <span dir="ltr">`MagnetAd.VideoVolume`</span> | <span dir="rtl">صدای آگهی ویدیویی، عددی بین `0f` و `1f` (پیش‌فرض `1f`). قبل از `Initialize` یا هر زمان بعد از آن — حتی وسط پخش — قابل تغییر است. مقادیر بیرون از بازه به همان بازه محدود می‌شوند.</span> |
| <span dir="ltr">`MagnetAd.VideoMuted`</span> | <span dir="rtl">بی‌صدا کردن ویدیو بدون پاک شدن `VideoVolume`؛ با `false` شدن دوباره، صدا به همان سطح قبلی برمی‌گردد.</span> |
| <span dir="ltr">`PlacementType`</span> | <span dir="rtl">نوع آگهیِ بارگذاری‌شده. پیش از `OnAdLoaded` برابر `UNKNOWN` است. جزئیات در [گام ۷](#گام-۷--آگهی-ویدیویی-صدا-و-جایزه).</span> |

> **دربارهٔ `IsLoaded`:** این پراپرتی را روی ترد اصلی و پیش از نمایش آگهی بخوانید. آمادگی آگهی ممکن است تا اجرای `Show()` تغییر کند؛ پس `OnAdFailedToShow` و خطای `AD_EXPIRED` را هم مدیریت کنید. پس از انقضا، آگهی تازه درخواست کنید. هر نمایش موفق آگهی را مصرف می‌کند؛ برای نمایش بعدی باید `RequestAd()` بزنید. زمان انقضا را با تایمر ثابت محاسبه نکنید.

> **فراخوانی از تردهای دیگر:** همهٔ متدهای عمومی را می‌توانید از هر تردی صدا بزنید (مثلاً داخل `ContinueWith` فایربیس). SDK خودش کار را به ترد اصلی منتقل می‌کند. همهٔ رویدادها هم همیشه روی ترد اصلی Unity صادر می‌شوند.

---

## کدهای خطا

مقدار `AdError.Code` را همیشه با ثابت‌های کلاس `AdErrorCode` مقایسه کنید، نه با رشتهٔ دستی.

| ثابت C# | معنی |
|---------|------|
| <span dir="ltr">`AdErrorCode.NOT_INITIALIZED`</span> | <span dir="rtl">قبل از `Initialize` موفق، RequestAd/Show صدا زده شده است.</span> |
| <span dir="ltr">`AdErrorCode.NETWORK_ERROR`</span> | <span dir="rtl">سرور در دسترس نبود / خطای شبکه.</span> |
| <span dir="ltr">`AdErrorCode.SERVER_ERROR`</span> | <span dir="rtl">خطای سمت سرور (5xx).</span> |
| <span dir="ltr">`AdErrorCode.INVALID_RESPONSE`</span> | <span dir="rtl">پاسخ سرور قابل پردازش نبود.</span> |
| <span dir="ltr">`AdErrorCode.ASSET_LOAD_FAILED`</span> | <span dir="rtl">دانلود یا نمایش تصویر یا ویدیوی آگهی ناموفق بود.</span> |
| <span dir="ltr">`AdErrorCode.NO_FILL`</span> | <span dir="rtl">در حال حاضر آگهی مناسبی برای این درخواست وجود ندارد. خطا نیست؛ کمی بعد دوباره درخواست دهید.</span> |
| <span dir="ltr">`AdErrorCode.AD_NOT_READY`</span> | <span dir="rtl">`Show()` بدون آگهیِ بارگذاری‌شده صدا زده شد.</span> |
| <span dir="ltr">`AdErrorCode.AD_EXPIRED`</span> | <span dir="rtl">آگهیِ بارگذاری‌شده منقضی شده است. با `RequestAd()` آگهی تازه بگیرید؛ مدت اعتبار ثابتی فرض نکنید.</span> |
| <span dir="ltr">`AdErrorCode.ACTIVITY_UNAVAILABLE`</span> | <span dir="rtl">صفحهٔ برنامه در دسترس نبود و نمایش ممکن نشد.</span> |
| <span dir="ltr">`AdErrorCode.SHOW_FAILED`</span> | <span dir="rtl">خطای نامشخص هنگام نمایش آگهی.</span> |
| <span dir="ltr">`AdErrorCode.TIMEOUT`</span> | <span dir="rtl">دریافت آگهی خیلی طول کشید.</span> |
| <span dir="ltr">`AdErrorCode.UNEXPECTED_AD_TYPE`</span> | <span dir="rtl">سرور نوعی از آگهی فرستاد که این نسخه از SDK نمی‌شناسد.</span> |
| <span dir="ltr">`AdErrorCode.VIDEO_PLAYBACK_ERROR`</span> | <span dir="rtl">پخش ویدیو با خطا متوقف شد.</span> |
| <span dir="ltr">`AdErrorCode.VIDEO_SERVER_DIED`</span> | <span dir="rtl">پخش‌کنندهٔ ویدیوی سیستم‌عامل از کار افتاد (معمولاً مشکل خود دستگاه است).</span> |
| <span dir="ltr">`AdErrorCode.VIDEO_TIMEOUT`</span> | <span dir="rtl">ویدیو شروع به پخش نکرد یا وسط کار گیر کرد و هیچ پاسخی نداد؛ SDK آگهی را بست.</span> |
| <span dir="ltr">`AdErrorCode.UNKNOWN`</span> | <span dir="rtl">سایر خطاها.</span> |

کدهای تکمیلی خطای بنر:

| ثابت C# | معنی |
|---------|------|
| <span dir="ltr">`AdErrorCode.UNKNOWN_PLACEMENT`</span> | <span dir="rtl">سرور این Placement Id را نمی‌شناسد.</span> |
| <span dir="ltr">`AdErrorCode.PLACEMENT_INACTIVE`</span> | <span dir="rtl">جایگاه در پنل غیرفعال است.</span> |
| <span dir="ltr">`AdErrorCode.REJECTED_DEVICE`</span> | <span dir="rtl">آگهی روی این دستگاه در دسترس نیست.</span> |
| <span dir="ltr">`AdErrorCode.THROTTLED`</span> | <span dir="rtl">آگهی تازه خیلی زود بعد از آگهی قبلی درخواست شد. آگهی فعلی سر جایش می‌ماند.</span> |
| <span dir="ltr">`AdErrorCode.NO_ELIGIBLE_CAMPAIGN`</span> | <span dir="rtl">فعلاً هیچ کمپینی با این درخواست جور نیست.</span> |
| <span dir="ltr">`AdErrorCode.FREQUENCY_CAPPED`</span> | <span dir="rtl">آگهی فعلاً در دسترس نیست؛ بارگذاری‌های بعدی را به بنر بسپارید.</span> |

---

## عیب‌یابی مشکلات رایج

| نشانه | علت و راه‌حل |
|-------|--------------|
| خطای `The type or namespace name 'MagnetAdSDK' could not be found` | یا پکیج کامل نصب نشده (خطای دیگری در Console را برطرف کنید)، یا `using MagnetAdSDK;` را فراموش کرده‌اید. |
| کرش هنگام `Initialize` روی دستگاه با `NoClassDefFoundError: kotlinx/coroutines/...` (یا okhttp/serialization) | وابستگی‌های Gradle اضافه نشده‌اند — [گام ۲](#گام-۲--وابستگیهای-gradle) را انجام دهید. |
| ‏`AbstractMethodError` هنگام پردازش پاسخ آگهی | نسخه‌های نهایی Serialization Core و JSON و قواعد تحمیل نسخهٔ قدیمی را بررسی کنید؛ بخش «بررسی نسخه‌های Serialization» را ببینید. |
| کرش هنگام اولین درخواست آگهی با `NoClassDefFoundError: com/google/android/gms/ads/identifier/AdvertisingIdClient` | وابستگی `play-services-ads-identifier` اضافه نشده است — [گام ۲](#گام-۲--وابستگیهای-gradle) را انجام دهید. |
| خطای بیلد `Duplicate class kotlin...` یا `Duplicate class okhttp3...` | پلاگین دیگری همین کتابخانه‌ها را به‌صورت **jar/aar خام** در `Plugins/Android` گذاشته است. فایل خام تکراری را حذف کنید تا نسخهٔ Maven جایگزین شود. |
| خطای بیلد `Duplicate class kotlin.collections.jdk8...` (یا هر کلاسی از `kotlin-stdlib-jdk7` / `kotlin-stdlib-jdk8`) | این حالت با حذف فایل خام درست نمی‌شود. از Kotlin 1.8 به بعد، `kotlin-stdlib-jdk7` و `kotlin-stdlib-jdk8` داخل خودِ `kotlin-stdlib` ادغام شده‌اند. اگر پلاگین دیگری نسخهٔ قدیمی (مثلاً `1.6.x`) از آن دو را بیاورد، همان کلاس‌ها دوبار وارد بیلد می‌شوند. در پروژه‌های اندروید معمولی، پلاگین Kotlin این تداخل را خودکار حل می‌کند، اما بیلد Unity آن پلاگین را ندارد، پس باید دستی حل شود. این بلوک را در `mainTemplate.gradle` اضافه کنید: <div dir="ltr"><br>`configurations.all {`<br>`  resolutionStrategy.eachDependency { details ->`<br>`    if (details.requested.group == 'org.jetbrains.kotlin' && details.requested.name.startsWith('kotlin-stdlib-jdk')) {`<br>`      details.useTarget 'org.jetbrains.kotlin:kotlin-stdlib:2.0.21'`<br>`    }`<br>`  }`<br>`}`</div> |
| ‏Gradle نمی‌تواند وابستگی‌ها را دانلود کند (`Could not find androidx...` یا `Could not resolve ...`) | ‏`dl.google.com` در دسترس نیست (مسدودسازی منطقه‌ای). در Publishing Settings گزینهٔ **Custom Gradle Settings Template** را فعال کنید و در `settingsTemplate.gradle` میرور `maven { url 'https://maven.myket.ir/' }` را **قبل از** `google()` در **هر دو** بلوک `pluginManagement` و `dependencyResolutionManagement` اضافه کنید. (اگر میرور بعد از `google()` باشد، دانلود شکست می‌خورد.) |
| روی دستگاه `OnAdFailedToLoad(NETWORK_ERROR)` | دسترسی **دستگاه** به سرور سرویس را بررسی کنید. |
| در Editor هشدار `Ads are only available in Android builds` | رفتار طبیعی است — نمایش آگهی فقط در بیلد اندروید پشتیبانی می‌شود؛ روی دستگاه آزمایش کنید. |
| مارکت نصب‌شده باز نمی‌شود و به مرورگر می‌رود | بخش `<queries>` هنگام merge حذف شده است؛ خروجی merged manifest بیلد را بررسی کنید (باید سه پکیج مارکت را داشته باشد). |
| ‏`Show()` بلافاصله `AD_NOT_READY` می‌دهد | قبل از نمایش، `RequestAd()` بزنید و منتظر `OnAdLoaded` بمانید. |
| ‏`AD_EXPIRED` هنگام نمایش | آگهی پیش از نمایش منقضی شده است. در کال‌بک خطا دوباره `RequestAd()` بزنید و منتظر `OnAdLoaded` بمانید. |
| ‏`OnRewarded` هیچ‌وقت صادر نمی‌شود | یا جایگاه از نوع جایزه‌دار نیست (Placement Id را بررسی کنید)، یا کاربر ویدیو را پیش از تماشای کافی بسته است. `Initialize` را با `debugMode: true` صدا بزنید و لاگ‌های `MagnetAd` را در logcat بخوانید. |
| ‏`OnAdFailedToShow(VIDEO_TIMEOUT)` | پخش‌کنندهٔ ویدیو گیر کرده است. اگر بارها تکرار شد، مدل دستگاه را برای تیم مگنت بفرستید. |
| بنر نمایش داده نمی‌شود | ‏`OnAdFailedToLoad` را بررسی کنید: `UNKNOWN_PLACEMENT` یا `PLACEMENT_INACTIVE` یعنی شناسه یا تنظیم پنل درست نیست. همچنین مطمئن شوید `Hide()` را صدا نزده‌اید و `LoadAd()` بعد از `Initialize` موفق صدا زده شده است. |
| بنر دکمه‌های بازی را می‌پوشاند | بنر روی بازی رسم می‌شود. نوار بالا یا پایین صفحه (تا ۹۰ dp) را خالی بگذارید یا بنر را به لبهٔ دیگر ببرید. |
| روی دستگاه نصب نمی‌شود (Honor/Huawei) | حالت **Pure Mode** را در تنظیمات دستگاه خاموش کنید؛ همچنین مطمئن شوید بیلد شامل **ARM64** و Backend روی **IL2CPP** است. |

برای دیباگ بهتر، پیام‌های سمت یونیتی با پیشوند `[MagnetAd]` در Console و logcat قابل مشاهده‌اند.

---

## محدودیت‌ها

- فقط **بیلد اندروید** (iOS و Unity Editor پشتیبانی نمی‌شوند؛ در Editor و سایر پلتفرم‌ها همهٔ فراخوانی‌ها با هشدار، بی‌اثر و ناموفق برمی‌گردند).
- آگهی **Interstitial** (تصویری و ویدیویی جایزه‌دار) و آگهی **Banner**.
- بدون Native در این نسخه.
- بنر همیشه تمام‌عرض و بالا یا پایین صفحه است و نمی‌توان آن را داخل UI خودتان گذاشت.
- کد شما نمی‌تواند تعیین کند محتوای آگهی تصویر باشد یا ویدیو.

---

*نسخهٔ پکیج: `1.5.3` — در زمان اجرا از ثابت `MagnetAd.Version` قابل خواندن است.*

</div>
