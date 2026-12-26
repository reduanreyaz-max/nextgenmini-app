# Bridge Contract — window.NextGenAgentBridge

ওয়েবসাইট (`index.html`) এই ব্রিজ খোঁজে। ব্রিজ না থাকলে ওয়েবসাইট মোড (পরিকল্পনা + স্যান্ডবক্স ডেমো), ব্রিজ থাকলে আসল কাজ — তবে প্রতিটি ঝুঁকিপূর্ণ ধাপে অনুমতিসহ।

## মেথড
| মেথড | আর্গুমেন্ট | ফেরত | নোট |
|---|---|---|---|
| `getStatus()` | — | `{connected, accessibility, version}` (JSON string হলেও চলবে) | ওয়েবসাইটের উপরের ব্যাজ এটা দিয়ে বদলায় |
| `requestPermission(stepJson)` | step JSON string | `Promise<boolean>` | risk=mid/high হলে নেটিভ ডায়ালগ বাধ্যতামূলক; ডিফল্ট: না |
| `performStep(stepJson)` | step JSON string | `Promise<{ok, detail}>` | এক ধাপই চালাবে, পরের ধাপ নয় |
| `verify(stepJson)` | step JSON string | `Promise<{ok, detail}>` | "হয়ে গেছে" বলার আগে যাচাই |
| `openAccessibilitySettings()` | — | void | এক ট্যাপে সরাসরি এই অ্যাপের Accessibility সার্ভিস পেজ খুলবে — ব্যবহারকারী শুধু অন করবেন |
| `stopAll()` | — | void | সঙ্গে সঙ্গে সব বাতিল |

## Step আকার
```json
{"id":1,"type":"open_app|click|type|scroll|wait|send|verify","label":"বাংলা বিবরণ","target":"WhatsApp","text":"","risk":"low|mid|high"}
```

## নিষেধ (হার্ড রুল)
- পাসওয়ার্ড / OTP / PIN ফিল্ডে পড়া বা লেখা নয় — ফিল্ড দেখলেই থামুন, ব্যবহারকারীকে নিজে বসাতে বলুন
- পেমেন্ট নিশ্চিত করা, মেসেজ পাঠানো, কল, পোস্ট, ডিলিট — স্পষ্ট অনুমতি ছাড়া নয়
- অনুমতি ডায়ালগে ঠিক কী হবে তা বাংলায় স্পষ্ট লিখুন (কাকে, কী, কত টাকা)
- STOP overlay সবসময় দৃশ্যমান; STOP মানেই সঙ্গে সঙ্গে বন্ধ, কোনো "আরেকটা ধাপ" নয়
- প্রতিটি সিদ্ধান্ত অডিট লগে লিখুন
