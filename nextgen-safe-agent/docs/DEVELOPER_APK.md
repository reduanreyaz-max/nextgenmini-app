# Developer APK Guide — NextGen Safe Agent

লক্ষ্য: এই ওয়েবসাইটকে APK বানানো, যাতে APK খুললেই এজেন্ট কাজ শুরু করে। ওয়েবসাইটের কোড বদলানোর দরকার নেই — শুধু নেটিভ ব্রিজ যোগ করুন।

## পথ A — Capacitor (সহজ)
```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "NextGen Safe Agent" com.nextgen.safeagent --web-dir=.
npx cap add android
npx cap sync
npx cap open android   # Android Studio থেকে build
```
- App name: `NextGen Safe Agent`, icon: `icon.svg` থেকে PNG বানিয়ে mipmap-এ বসান (adaptive icon, safe-zone রাখুন)
- `capacitor.config` এ `webDir: "."` যাতে index.html-ই হোম হয়

## পথ B — খাঁটি WebView
- `WebView` + `javaScriptEnabled=true`, `domStorageEnabled=true`
- `addJavascriptInterface(bridge, "NextGenAgentBridge")`
- লোকাল ফাইল থেকে লোড করুন (`file:///android_asset/index.html`) অথবা প্রকাশিত URL থেকে

## ব্রিজ বাস্তবায়ন
`docs/BRIDGE_CONTRACT.md` অনুযায়ী ৫টি মেথড। নমুনা কাঠামো: `android/` ফোল্ডারে।

## AccessibilityService
1. `android/AndroidManifest.snippet.xml` থেকে service ঘোষণা নিন
2. `android/accessibility_service_config.xml` কপি করুন
3. ব্যবহারকারীকে সেটিংসে গিয়ে সার্ভিস চালু করতে গাইড করুন (অ্যাপ নিজে চালু করতে পারে না — Android-এর নিয়ম)
4. স্ক্রিন পড়া: `rootInActiveWindow` গাছ; ক্লিক: `ACTION_CLICK`; টাইপ: `ACTION_SET_TEXT`
5. **পাসওয়ার্ড ফিল্ড (`isPassword`) দেখলেই থামুন** — কখনো পড়বেন/লিখবেন না

## অনুমতি ও STOP
- risk=mid/high ধাপে নেটিভ ডায়ালগ: "WhatsApp-এ আলিফকে এই মেসেজ পাঠাবো?" [হ্যাঁ] [না]
- STOP overlay (`SYSTEM_ALERT_WINDOW`) সবসময় উপরে; চাপলেই queue বাতিল
- প্রতিটি সিদ্ধান্ত লগে লিখুন

## API কী
- ব্যবহারকারীর নিজের কী; Android Keystore/EncryptedSharedPreferences-এ রাখুন
- রিপো/কোডে কী হার্ডকোড করবেন না

## Play Store সতর্কতা
- Accessibility ব্যবহারের সৎ ঘোষণা ও ডেমো ভিডিও লাগবে; নীতি না মানলে অ্যাপ বাতিল হতে পারে
- নিজের/পরিচিতদের ফোনে সাইডলোড করে আগে পরীক্ষা করুন

## পরীক্ষার চেকলিস্ট
- [ ] APK খুললে উপরে "APK ব্রিজ সংযুক্ত ✅" দেখায়
- [ ] কম ঝুঁকির কাজ (YouTube খোঁজা) ধাপে ধাপে চলে
- [ ] মেসেজ পাঠানোর আগে অনুমতি ডায়ালগ আসে; "না" দিলে পাঠায় না
- [ ] পাসওয়ার্ড ফিল্ডে এজেন্ট থেমে যায়
- [ ] STOP চাপলে সঙ্গে সঙ্গে সব বন্ধ
- [ ] কাজ শেষে যাচাইয়ের ফলাফল দেখায়
