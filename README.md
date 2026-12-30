# Realme / OPPO / OnePlus Hidden Features Unhide (ColorOS, OxygenOS, Realme UI, no root)

**हिंदी:** Realme (Realme UI), OPPO (ColorOS) और OnePlus (OxygenOS) तीनों का software एक ही base (oplus / ColorOS) पर बना है। इसलिए इस repo के तरीके इन तीनों brands के phones पर काम कर सकते हैं। हर feature के साथ command, वो क्या करता है, और undo (वापस पहले जैसा करने की command) लिखी है। सब कुछ adb से होता है, जो Termux में phone पर ही चलता है, कोई computer और कोई root नहीं चाहिए।

**English:** Realme (Realme UI), OPPO (ColorOS) and OnePlus (OxygenOS) all run on the same base (oplus / ColorOS). So the methods in this repo can work on phones from all three brands. Every item has the command, what it does, and how to undo it. Everything runs through adb from Termux on the phone itself, no computer and no root needed.

### Supported phones / कौन से phones

| Brand | Software | Status |
|---|---|---|
| Realme | Realme UI / ColorOS 17 | ✅ **Tested on Realme 14 Pro+ (ColorOS 17, India build)**: हमने सिर्फ़ इसी phone पर आज़माया (the only phone we tested) |
| OPPO | ColorOS 15/16/17 | 🔵 शायद चलेगा, हमने test नहीं किया (likely works, not tested by us) |
| OnePlus | OxygenOS 15/16 (ColorOS base) | 🔵 शायद चलेगा, हमने test नहीं किया। Shelf वाला तरीका OnePlus guides से ही आया है (likely works, not tested by us; the Shelf method itself comes from OnePlus guides) |

**हिंदी, हर phone के लिए नियम:**
1. कुछ भी बदलने से पहले हर section की **"check first"** command चलाइए, ताकि पता चले कि आपके phone में वो setting या app है या नहीं, और पुरानी value लिख लीजिए।
2. कुछ गड़बड़ लगे तो उसी section की **undo** command चलाइए, या phone restart कीजिए।
3. **Package के नाम brand के हिसाब से बदल सकते हैं।** OnePlus पर कई apps `com.oneplus.*` नाम से होते हैं, OPPO/Realme पर `com.coloros.*`, `com.oplus.*`, `com.oppo.*` या `com.heytap.*`। अपने phone का सही नाम ऐसे ढूँढिए:
   ```
   adb shell pm list packages | grep -i -E "oneplus|coloros|oplus|oppo|heytap"
   ```

**English, rules for every phone:**
1. Before changing anything, run each section's **"check first"** command to see whether your phone has that setting or app, and write down the old value.
2. If something looks wrong, run that section's **undo**, or restart the phone.
3. **Package names can differ by brand.** On OnePlus many apps are `com.oneplus.*`; on OPPO/Realme they are `com.coloros.*`, `com.oplus.*`, `com.oppo.*` or `com.heytap.*`. Find your phone's exact name with the command above.

### Status labels / स्थिति के निशान

| Label | हिंदी | English |
|---|---|---|
| ✅ **CONFIRMED** | इस phone पर चलाकर देखा, काम किया | Tested on this phone, it worked |
| 🟡 **SUGGESTED** | command दी गई, पर नतीजा अभी पक्का नहीं | Command given, result not confirmed yet |
| 🔵 **ONEPLUS, UNTESTED** | OnePlus/OPPO users ने किया, Realme पर अभी नहीं आज़माया | Done by OnePlus/OPPO users, not yet tried on Realme |
| ❌ **DID NOT WORK** | आज़माया, नहीं चला | Tried, did not work |

> ⚠️ **हिंदी:** ये unofficial tweaks हैं। हर command undo हो सकती है, पर अपनी ज़िम्मेदारी पर चलाइए। कोई बदलाव समझ न आए तो undo चला दीजिए या phone restart कीजिए।
> **English:** These are unofficial tweaks. Every command can be undone, but run them at your own risk. If something behaves oddly, run the undo or restart the phone.

---

## Contents

1. [Setup: Termux and adb, step by step (beginner guide)](#1-setup-termux-and-adb-step-by-step-beginner-guide)
2. [Tips and troubleshooting](#2-tips-and-troubleshooting)
3. [Shelf on the left swipe page instead of Google Discover ✅](#3-shelf-on-the-left-swipe-page-instead-of-google-discover-)
   - [Panoramic AOD: option ✅, lock screen 🟡](#3b-panoramic-aod-full-lock-screen-always-on-display-)
4. [Re-enabling disabled system packages 🟡](#4-re-enabling-disabled-system-packages-)
5. [Hidden settings tweaks 🟡](#5-hidden-settings-tweaks-)
6. [OnePlus users' tweaks, not yet tested on Realme 🔵](#6-oneplus-users-tweaks-not-yet-tested-on-realme-)
7. [What is left out on purpose](#7-what-is-left-out-on-purpose)
8. [Sources](#8-sources)

---

## 1. Setup: Termux and adb, step by step (beginner guide)

**हिंदी:** ये पूरा setup एक बार करना है। इसके बाद phone अपने आप से ही (Wi-Fi पर) adb से जुड़ जाता है, और इस repo की सारी commands Termux में चलती हैं। कोई computer नहीं चाहिए, root नहीं चाहिए।

**English:** You do this setup once. After it, the phone connects to itself over Wi-Fi with adb, and every command in this repo runs in Termux. No computer, no root.

> 📝 नीचे `<IP>`, `<PAIRING_PORT>`, `<PORT>` और `<CODE>` सिर्फ़ जगह भरने के निशान हैं। इनकी जगह वही लिखिए जो आपके phone की screen पर दिखे (these are placeholders; type what your own phone shows).

### Step 1: Termux डाउनलोड करें / Download Termux

**हिंदी:**
1. Phone के browser में Termux का official GitHub page खोलें: https://github.com/termux/termux-app/releases
2. सबसे ऊपर वाली (Latest) release में **Assets** खोलें।
3. वो file डाउनलोड करें जिसके नाम के आख़िर में **`arm64-v8a.apk`** लिखा हो। Realme 14 Pro+ का processor arm64 है, तो यही सही file है।
4. चाहें तो F-Droid से भी ले सकते हैं: https://f-droid.org/packages/com.termux/
5. **Play Store वाला Termux न लें।** वो अलग build है और पुराने guides उसके साथ ठीक से नहीं चलते। और GitHub और F-Droid वाले builds को आपस में न मिलाएँ: एक से install किया हो तो plugins (जैसे Termux:API) भी उसी जगह से लें, वरना install नहीं होंगे।

**English:**
1. Open Termux's official GitHub releases page in the phone's browser: https://github.com/termux/termux-app/releases
2. Open **Assets** under the newest (Latest) release.
3. Download the file whose name ends in **`arm64-v8a.apk`**. The Realme 14 Pro+ has an arm64 processor, so this is the right one.
4. F-Droid works too: https://f-droid.org/packages/com.termux/
5. **Don't use the Play Store Termux.** It's a different build, and older guides don't match it. Also don't mix GitHub and F-Droid builds: plugins such as Termux:API must come from the same place as Termux itself, or they won't install.

### Step 2: Termux install करें / Install Termux

**हिंदी:**
1. डाउनलोड हुई APK पर tap करें।
2. Phone "unknown apps" की permission माँगे, तो browser (या file manager) के लिए **Allow from this source** on करें।
3. Install पर tap करें, फिर Termux खोलें। पहली बार वो कुछ सेकंड setup करेगा, इंतज़ार करें।
4. Battery वाली रोक हटाएँ, ताकि Termux बीच में बंद न हो: Settings > Apps > Termux > Battery > **Allow background activity** (या Unrestricted)।

**English:**
1. Tap the downloaded APK.
2. If the phone asks about "unknown apps", turn on **Allow from this source** for your browser (or file manager).
3. Tap Install, then open Termux. The first launch sets itself up for a few seconds; wait for it.
4. Remove the battery limit so Termux isn't killed mid-way: Settings > Apps > Termux > Battery > **Allow background activity** (or Unrestricted).

### Step 3: Termux update करें और adb install करें / Update Termux and install adb

Termux में ये एक-एक करके चलाइए (run these one at a time in Termux). कोई सवाल पूछे (`[Y/n]` या कोई file रखने का), तो Enter दबा दीजिए (press Enter for the default):

```
pkg update && pkg upgrade
```
```
pkg install android-tools
```

Check करें कि adb आ गया (check that adb is installed):
```
adb version
```
"Android Debug Bridge version ..." दिखे तो ठीक है (if you see it, you're set).

> **हिंदी:** `pkg update` पर mirror वाला error आए, तो `termux-change-repo` चलाकर कोई दूसरा mirror चुनें और फिर से `pkg update` करें।
> **English:** If `pkg update` shows a mirror error, run `termux-change-repo`, pick another mirror, then run `pkg update` again.

### Step 4: Developer options चालू करें / Turn on Developer options (Realme / ColorOS)

**हिंदी:**
1. **Settings > About device** खोलें।
2. **Version** पर जाएँ।
3. **Build number** पर लगातार 7 बार tap करें। Phone का lock (PIN/pattern) माँगे तो डालें।
4. "You are now a developer" जैसा message आएगा।
5. अब Developer options यहाँ मिलेंगे: **Settings > Additional settings > Developer options**।

**English:**
1. Open **Settings > About device**.
2. Go to **Version**.
3. Tap **Build number** 7 times in a row. Enter your screen lock if asked.
4. You'll see a message like "You are now a developer".
5. Developer options are now at **Settings > Additional settings > Developer options**.

### Step 5: Developer options में ये चालू करें / Turn these on in Developer options

**हिंदी:**
1. सबसे ऊपर **Developer options** का main switch on करें।
2. **USB debugging** on करें (Wireless debugging के लिए ये ज़रूरी हो सकता है)।
3. **Wireless debugging** on करें। Phone **Wi-Fi से जुड़ा होना चाहिए** (कोई भी Wi-Fi, या दूसरे phone का hotspot), वरना ये on नहीं होगा। "Allow wireless debugging on this network?" पूछे तो Allow करें।
4. अगर list में **Disable permission monitoring** मिले, तो उसे भी on कर दें। ये ColorOS में कुछ adb commands (जैसे monkey, input) को चलने देता है। कई ColorOS 17 builds में ये option नहीं होता, तो न मिले तो कोई बात नहीं।
5. (Optional) **Disable adb authorization timeout** on करने से adb की permission जल्दी ख़त्म नहीं होती।

**English:**
1. Turn on the main **Developer options** switch at the top.
2. Turn on **USB debugging** (wireless debugging may need it).
3. Turn on **Wireless debugging**. The phone **must be on Wi-Fi** (any Wi-Fi, or another phone's hotspot) or it won't switch on. Tap Allow if it asks "Allow wireless debugging on this network?".
4. If you find **Disable permission monitoring**, turn it on too. On ColorOS it lets some adb commands (such as monkey and input) work. Many ColorOS 17 builds don't have it, so it's fine if it's missing.
5. (Optional) **Disable adb authorization timeout** stops adb's permission from expiring.

### Step 6: Split screen या floating window में Termux खोलें / Open Termux side by side

**हिंदी:** Pairing code वाली window तभी तक खुली रहती है जब तक आप Settings में हैं। दूसरे app पर जाते ही code बंद हो जाता है। इसलिए Settings और Termux दोनों एक साथ screen पर रखें:
- Recent apps खोलें, Termux के ऊपर वाले menu (⋮) में **Split screen** या **Floating window** चुनें, और दूसरी तरफ़ Settings > Wireless debugging खोलें।

**English:** The pairing-code window only stays open while you're in Settings; switching apps closes it. So keep Settings and Termux on screen together:
- Open Recent apps, use Termux's menu (⋮) to pick **Split screen** or **Floating window**, and open Settings > Wireless debugging in the other half.

### Step 7: Pair करें (सिर्फ़ पहली बार) / Pair (first time only)

**हिंदी:**
1. Wireless debugging में **Pair device with pairing code** पर tap करें।
2. वहाँ एक **6 अंकों का code** और **IP address & port** दिखेगा। ध्यान दें: ये pairing वाला port है।
3. Termux में (अपने phone पर दिखे IP और port से):
   ```
   adb pair <IP>:<PAIRING_PORT>
   ```
4. "Enter pairing code" आए तो वो 6 अंकों का `<CODE>` लिखें और Enter दबाएँ।
5. "Successfully paired" दिखे तो pairing हो गई। Settings में "Paired devices" में Termux/adb दिखेगा।

**English:**
1. In Wireless debugging, tap **Pair device with pairing code**.
2. It shows a **6-digit code** and an **IP address & port**. Note: this is the pairing port.
3. In Termux (with the IP and port your phone shows):
   ```
   adb pair <IP>:<PAIRING_PORT>
   ```
4. When it says "Enter pairing code", type the 6-digit `<CODE>` and press Enter.
5. "Successfully paired" means it worked. It will show under "Paired devices" in Settings.

### Step 8: Connect करें / Connect

**हिंदी:**
1. Pairing वाली window बंद करें और Wireless debugging के main screen पर देखें: वहाँ **IP address & Port** लिखा होगा। **ये port pairing वाले port से अलग होता है।**
2. Termux में:
   ```
   adb connect <IP>:<PORT>
   ```
3. Check करें:
   ```
   adb devices
   ```
4. List में आपका device और उसके आगे **`device`** लिखा हो, तो सब तैयार है। `unauthorized` दिखे तो phone की screen पर आई "Allow" वाली popup देखें। `offline` दिखे तो `adb disconnect` करके फिर से connect करें।

**English:**
1. Close the pairing window and look at the main Wireless debugging screen: it shows an **IP address & Port**. **This port is different from the pairing port.**
2. In Termux:
   ```
   adb connect <IP>:<PORT>
   ```
3. Check:
   ```
   adb devices
   ```
4. If your device shows with **`device`** next to it, you're ready. If it says `unauthorized`, look for the Allow popup on the phone. If it says `offline`, run `adb disconnect` and connect again.

### Step 9: अगली बार / Next time

**हिंदी:** Pairing दोबारा नहीं करनी पड़ती। पर Wireless debugging बंद-चालू करने, Wi-Fi बदलने या phone restart करने पर port बदल जाता है। तब सिर्फ़ Step 8 दोहराइए: Wireless debugging on करें, नया port देखें, `adb connect <IP>:<PORT>`।

**English:** You don't need to pair again. But the port changes when you toggle wireless debugging, change Wi-Fi or restart. Then just repeat Step 8: turn on wireless debugging, read the new port, `adb connect <IP>:<PORT>`.

### Step 10: Commands चलाने का तरीका / How to run the commands

**हिंदी:** इस repo की commands दो तरीके से चला सकते हैं:
- **एक-एक line:** हर command के आगे `adb shell` लगा है, उसे सीधे Termux में paste करें।
- **लंबी line कट जाए तो (Termux paste tip):** Termux कभी-कभी paste की हुई लंबी line का शुरू का हिस्सा खा जाता है। तब पहले `adb shell` अकेले चलाएँ, अंदर `adb shell` हटाकर छोटी command लिखें, और आख़िर में `exit`:
  ```
  adb shell
  settings put secure assistant_screen_type 1
  settings put secure assistant_screen_type_left_enable 1
  exit
  ```

**English:** You can run this repo's commands two ways:
- **One line at a time:** every command starts with `adb shell`; paste it straight into Termux.
- **If a long line gets cut (Termux paste tip):** Termux sometimes drops the start of a long pasted line. Then run `adb shell` alone first, type the short command inside without the `adb shell` prefix, and finish with `exit` (example above).

### Safety / सावधानी
- **हिंदी:** काम ख़त्म होने पर Wireless debugging बंद कर दें। Pairing code या port किसी को न बताएँ। इस repo की हर command का undo साथ में लिखा है।
- **English:** Turn wireless debugging off when you're done. Don't share your pairing code or port with anyone. Every command in this repo lists its undo.

---

## 2. Tips and troubleshooting

### 2a. Termux में लंबी line paste करने पर कट जाती है / Long pasted lines get cut in Termux

**हिंदी:** Termux कभी-कभी paste की हुई लंबी line का शुरू का हिस्सा खा जाता है (जैसे `adb she` कट गया और "No command l found" जैसा error आया)। हल: पहले सिर्फ़ `adb shell` चलाइए, फिर अंदर छोटी command, फिर `exit`।

**English:** Termux sometimes drops the start of a long pasted line (for example `adb she` went missing and you get "No command l found"). Fix: run `adb shell` alone first, then the short command inside it, then `exit`.

```
adb shell
settings put secure assistant_screen_type_left_enable 1
exit
```

अंदर (inside `adb shell`) commands `adb shell` के बिना लिखी जाती हैं (commands are typed without the `adb shell` prefix).

### 2b. "Disable permission monitoring" (ColorOS)

**हिंदी:** ColorOS में `monkey` या input वाली commands पर `SecurityException` आए, तो Developer options में "Disable permission monitoring" on कीजिए। इस phone के ColorOS 17 में ये option नहीं मिला, तो हो सकता है आपके build में भी न हो।

**English:** If `monkey` or input commands fail with `SecurityException` on ColorOS, turn on Developer options > "Disable permission monitoring". On this phone's ColorOS 17 the option was not found, so your build may not have it either.

### 2c. "adb: more than one device/emulator"

**हिंदी:** adb एक से ज़्यादा पुराने connections देख रहा है (अक्सर port बदलने के बाद)। पुराने हटाकर फिर से जोड़िए:
**English:** adb sees more than one connection (often an old one after the port changed). Clear them and connect again:
```
adb devices
adb disconnect
adb connect <IP>:<PORT>
adb devices
```

### 2d. "cmd: Failure calling service settings: Failed transaction (2147483646)"

**हिंदी:** मतलब command Termux में ही चल गई (prompt `~ $`), phone के adb shell के अंदर नहीं। पहले `adb shell` चलाइए। अंदर पहुँचने पर prompt phone के नाम जैसा दिखता है (जैसे `device-name:/ $`), फिर command चलाइए। या command के आगे `adb shell` लगाइए।
**English:** The command ran in Termux itself (prompt `~ $`) instead of inside the phone's adb shell. Run `adb shell` first; inside, the prompt looks like `device-name:/ $`. Then run the command. Or put `adb shell` in front of it.

---

## 3. Shelf on the left swipe page instead of Google Discover ✅

**हिंदी:** India वाले ColorOS में home screen पर बाएँ से दाएँ swipe करने पर (सबसे बाईं page) सिर्फ़ Google Discover या Turn off आता है। Home screen settings में Shelf का option नहीं था। Shelf app (`com.coloros.assistantscreen`, जिसमें steps/pedometer card है) phone में मौजूद थी। नीचे वाले तरीके से Shelf बाईं page पर आ गया और steps card भी दिखा। **✅ CONFIRMED, Dec 30 2026।**

**English:** On the India ColorOS build, the left-most home page (swipe left to right) only offers Google Discover or Turn off. Home screen settings had no Shelf option. The Shelf app (`com.coloros.assistantscreen`, with the steps/pedometer card) was on the phone. The method below put Shelf on the left page and the steps card showed. **✅ CONFIRMED, Dec 30 2026.**

### The fix that worked / जो तरीका चला

पहले अभी की value देखें (check the current value first):
```
adb shell settings get secure assistant_screen_type
```

फिर ये दोनों चलाएँ (then run both):
```
adb shell settings put secure assistant_screen_type 1
adb shell settings put secure assistant_screen_type_left_enable 1
```

अगर तुरंत न दिखे तो phone restart करें (restart the phone if it does not show).

**Undo / Google Discover वापस लाने के लिए:**
```
adb shell settings put secure assistant_screen_type 2
```

Termux line काट दे तो tip 2a देखें (if Termux cuts the line, see tip 2a).

**Source:** ये तरीका OnePlus users के guides से आया और Realme पर भी चला (this method comes from OnePlus guides and also worked on Realme):
- https://gadgetstouse.com/blog/2025/12/05/enable-oneplus-shelf-feature/
- https://droidwin.com/oneplus-disable-google-discover-and-replace-it-with-shelf/

**SetEdit वाला दूसरा रास्ता / Alternative with SetEdit:** adb के बजाय SetEdit app (`by4a.setedit22`) से भी यही दो values बदल सकते हैं। उसे पहले ये permission देनी होती है (grant it this permission first):
```
adb shell pm grant by4a.setedit22 android.permission.WRITE_SECURE_SETTINGS
```
Undo: `adb shell pm revoke by4a.setedit22 android.permission.WRITE_SECURE_SETTINGS`

### What we tried first that did not work / पहले क्या आज़माया जो नहीं चला

| Step | Command | Result |
|---|---|---|
| App है या नहीं / Is the app there | `adb shell pm list packages -a \| grep assistantscreen` | ✅ `package:com.coloros.assistantscreen` मिला (found) |
| App चालू करना / Enable the app | `adb shell pm enable com.coloros.assistantscreen` and `adb shell cmd package install-existing com.coloros.assistantscreen` | "installed for user 0", पर settings में Shelf option नहीं आया (no Shelf option appeared) ❌ |
| Monkey से खोलना / Open with monkey | `adb shell monkey -p com.coloros.assistantscreen 1` | `SecurityException` ❌ |
| Activity सीधे खोलना / Start activities directly | `adb shell am start -n com.coloros.assistantscreen/com.oplus.assistantscreen.shelf.activity.ShelfMainActivity` (also `...card.step.ui.StepStatisticActivity`, `...setting.AssistantScreenSettingActivity`) | `Permission Denial ... requires oppo.permission.OPPO_COMPONENT_SAFE` (adb को ये permission नहीं मिलती / adb cannot hold it) ❌ |
| Deep link | `adb shell am start -a android.intent.action.VIEW -d "assistantscreen://shelf/shelfMainPage"` | कोई error नहीं, पर Shelf दिखा नहीं (no error, but Shelf did not visibly open) ❌ |
| Swipe down पर Shelf | Home screen settings > swipe down > Shelf | ✅ ये पहले से मौजूद था (already available, a fallback) |

Deep links ढूँढने वाली command (to list Shelf's deep links):
```
adb shell dumpsys package com.coloros.assistantscreen | grep -A8 DeeplinkBridgeActivity | grep -i -E "scheme|authority|path"
```

---

## 3B. Panoramic AOD (full lock-screen Always On Display) ✅🟡

**हिंदी:** Panoramic AOD में Always On Display पूरी lock screen जैसा दिखता है (wallpaper के साथ)। ये feature पहले सिर्फ़ महँगे (flagship) phones में मिलता था। Realme 14 Pro+ पर ये settings बदलने से Settings में Panoramic का option आ गया (**✅ CONFIRMED, ColorOS 17, Dec 31 2026**)। पर lock screen पर ये सच में चलता है या नहीं, ये **🟡 अभी पक्का नहीं**: option on करने के बाद भी lock screen पर नहीं दिखा।

**English:** Panoramic AOD makes Always On Display look like the full lock screen (with the wallpaper). It was a flagship-only feature. On the Realme 14 Pro+, these settings made the Panoramic option appear in Settings (**✅ CONFIRMED, ColorOS 17, Dec 31 2026**). Whether it actually shows on the lock screen is **🟡 not confirmed yet**: with the option on, it did not show on the lock screen.

### Check first / पहले देखें
`adb shell` के अंदर (inside `adb shell`):
```
settings list secure | grep -i panoramic
```
इस phone पर ये दिखा था (this phone showed):
```
oplus_keyguard_panoramic_aod_all_day_support=0
oplus_keyguard_panoramic_aod_support=0
panoramic_aod_enable=0
panoramic_aod_rate=2000
panoramic_forced_disable_state=0
```

### Enable / चालू करें
```
adb shell
settings put secure oplus_keyguard_panoramic_aod_support 1
settings put secure panoramic_aod_enable 1
exit
```
पूरे दिन वाला panoramic AOD चाहिए तो ये भी (optional, all day; uses more battery / battery ज़्यादा खर्च होगी):
```
settings put secure oplus_keyguard_panoramic_aod_all_day_support 1
```
फिर phone की Always-on display settings में Panoramic option देखें (then look for the Panoramic option in the Always-on display settings).

### Option on है पर lock screen पर नहीं चल रहा? / Option is on but it doesn't show on the lock screen?
**हिंदी:** ये आज़माइए (अभी पक्का नहीं कि इनसे चलेगा):
1. Always-on display का main switch on हो।
2. AOD style में Panoramic चुना हुआ हो।
3. Display time "All day" या "Smart" पर हो (Scheduled पर नहीं)।
4. Battery saver बंद हो, फिर phone restart करें।
5. अगर फिर भी न चले, तो हो सकता है इस phone का display panel panoramic AOD support न करता हो, तब undo कर दें।

**English:** Try these (not confirmed that they fix it):
1. Turn the Always-on display master switch on.
2. Pick Panoramic as the AOD style.
3. Set display time to "All day" or "Smart" (not Scheduled).
4. Turn battery saver off, then restart the phone.
5. If it still doesn't show, the display panel may not support panoramic AOD; run the undo.

### Undo / वापस पहले जैसा
```
adb shell
settings put secure oplus_keyguard_panoramic_aod_support 0
settings put secure panoramic_aod_enable 0
settings put secure oplus_keyguard_panoramic_aod_all_day_support 0
exit
```

**Source:** key names from TrueColorOS: https://github.com/thedeadunknown/TrueColorOS

---

## 4. Re-enabling disabled system packages 🟡

**हिंदी:** `pm list packages -d` में ये packages बंद (disabled) मिले। इन्हें वापस चालू करने की commands एक-एक करके दी गईं। 🟡 हर एक का नतीजा अभी पक्का नहीं लिखा गया।
**English:** These packages showed up as disabled in `pm list packages -d`. Commands to turn them back on were given one by one. 🟡 The result of each is not confirmed yet.

**Check first:** बंद packages देखने के लिए (list disabled packages). दूसरे brand के phone पर नाम अलग हो सकते हैं (names may differ on other brands):
```
adb shell pm list packages -d
```

| Package | क्या है / What it is | Enable | Undo |
|---|---|---|---|
| `com.oplus.ocar` | Car connect / car mode | `adb shell pm enable com.oplus.ocar` | `adb shell pm disable-user --user 0 com.oplus.ocar` |
| `com.heytap.browser` | ColorOS/HeyTap browser | `adb shell pm enable com.heytap.browser` | `adb shell pm disable-user --user 0 com.heytap.browser` |
| `com.google.android.ims` | Carrier services (RCS/IMS) | `adb shell pm enable com.google.android.ims` | `adb shell pm disable-user --user 0 com.google.android.ims` |
| `com.oppo.quicksearchbox` | Quick search | `adb shell pm enable com.oppo.quicksearchbox` | `adb shell pm disable-user --user 0 com.oppo.quicksearchbox` |
| `com.android.virtualization.terminal` | Android's Linux terminal (needs virtual machine support) | `adb shell pm enable com.android.virtualization.terminal` | `adb shell pm disable-user --user 0 com.android.virtualization.terminal` |
| `com.android.nfc` | NFC service | `adb shell pm enable com.android.nfc` | `adb shell pm disable-user --user 0 com.android.nfc` |

**जानबूझकर छोड़े गए / Skipped on purpose:** `com.oplus.customize.coreapp` और `com.google.android.gms.supervision` को चालू नहीं किया (not enabled, by choice).

> **हिंदी:** Linux terminal के लिए phone में तेज़ virtual machine support चाहिए। इस phone में उसकी जाँच का output खाली आया, यानी support नहीं है, तो terminal app चालू होकर भी शायद नहीं चलेगा।
> **English:** The Linux terminal needs hardware virtual machine support. The check on this phone came back empty, so the terminal app will likely not run even when enabled.

---

## 5. Hidden settings tweaks 🟡

**हिंदी:** ये commands दी गईं, पर ColorOS हर एक को माने, ये पक्का नहीं। 🟡 अभी कोई भी confirm नहीं हुई। हर एक undo हो सकती है।
**English:** These commands were given, but ColorOS may ignore some of them. 🟡 None is confirmed yet. Each one can be undone.

### 5a. Faster animations (0.5x) / तेज़ animations
```
adb shell settings put global window_animation_scale 0.5
adb shell settings put global transition_animation_scale 0.5
adb shell settings put global animator_duration_scale 0.5
```
**Undo:** तीनों में `0.5` की जगह `1` (use `1` instead of `0.5` in all three).

### 5b. Apps in a small floating window (freeform) / छोटी खिड़की में apps
```
adb shell settings put global enable_freeform_support 1
adb shell settings put global force_resizable_activities 1
```
इसके बाद phone restart करें (restart afterwards).
**Undo:** दोनों में `1` की जगह `0` (use `0` instead of `1`), फिर restart.

### 5c. Seconds in the status bar clock / घड़ी में seconds
```
adb shell settings put secure clock_seconds 1
```
**Undo:** `adb shell settings put secure clock_seconds 0`

### 5d. Hide status bar icons (icon_blacklist) / status bar के icons छिपाना
उदाहरण: rotate और headset icons छिपाना (example: hide the rotate and headset icons):
```
adb shell settings put secure icon_blacklist rotate,headset
```
**Undo:** `adb shell settings delete secure icon_blacklist`
> ColorOS अपना status bar इस्तेमाल करता है, तो ये शायद असर न करे (ColorOS uses its own status bar, so this may have no effect).

### 5e. Vibrate icon in the status bar / vibrate icon दिखाना
```
adb shell settings put secure status_bar_show_vibrate_icon 1
```
**Undo:** `adb shell settings put secure status_bar_show_vibrate_icon 0`

### 5f. Block ads across the phone with Private DNS / Private DNS से ads रोकना
```
adb shell settings put global private_dns_mode hostname
adb shell settings put global private_dns_specifier dns.adguard-dns.com
```
**Undo:** `adb shell settings put global private_dns_mode off`
> यही Settings > Connection & sharing > Private DNS से भी हो सकता है (the same can be set from Settings).

### Reading the phone's settings / phone की settings पढ़ना
नई hidden keys ढूँढने के लिए (to look for more hidden keys), ये सिर्फ़ पढ़ती हैं, कुछ बदलती नहीं (read-only):
```
adb shell settings list global > /sdcard/global.txt
adb shell settings list secure > /sdcard/secure.txt
adb shell settings list system > /sdcard/system.txt
```

---

## 6. OnePlus users' tweaks, not yet tested on Realme 🔵

**हिंदी:** OnePlus, OPPO और Realme का software एक ही base (oplus) पर है। Shelf वाला तरीका OnePlus से आया और Realme पर चला। नीचे OnePlus/OPPO users के ऐसे बिना root वाले tweaks हैं जो ColorOS 16/17 पर बंद या सिर्फ़ महँगे (flagship) phones में मिलने वाले features खोलते हैं। 🔵 कोई भी Realme 14 Pro+ पर अभी नहीं आज़माया।

**English:** OnePlus, OPPO and Realme share one software base (oplus). The Shelf method came from OnePlus and worked on Realme. Below are non-root tweaks OnePlus/OPPO users use on ColorOS 16/17 to unlock features that are hidden or kept for flagship phones. 🔵 None is tested on the Realme 14 Pro+ yet.

### Try first: read before you write / पहले पढ़िए, फिर बदलिए
**हिंदी:** इन keys का namespace (global, secure या system) source ने नहीं बताया। पहले देखिए कि आपके phone में key है या नहीं और किस namespace में है।
**English:** The source does not say which namespace (global, secure or system) these keys live in. First check whether your phone has the key and where.
```
adb shell settings list secure | grep -i -E "aod|panoramic"
adb shell settings list system | grep -i -E "aod|panoramic"
adb shell settings list global | grep -i -E "aod|panoramic"
```
जिस namespace में key मिले, उसी में `settings put` करें, और पुरानी value लिख लें, ताकि undo में वही डाल सकें (use the namespace where the key shows up, and write down the old value so the undo can restore it).

### 6a. Always On Display and panoramic (full-screen) AOD

> ✅🟡 **Panoramic AOD का option Realme पर आ गया, lock screen पर चलना अभी पक्का नहीं, [section 3B](#3b-panoramic-aod-full-lock-screen-always-on-display-) देखें (option confirmed on Realme, lock screen not yet; see section 3B).** नीचे की बाकी AOD keys (`Setting_AodState` वगैरह) 🔵 अभी untested हैं (the other AOD keys below are still untested).
**हिंदी:** TrueColorOS project ये keys बताता है जिनसे AOD और panoramic AOD (पूरी lock screen वाला AOD, जो पहले flagship phones में था) खुलता है।
**English:** The TrueColorOS project lists these keys for AOD and panoramic AOD (the full lock-screen AOD that flagship phones get).

| Key | Values | Undo |
|---|---|---|
| `Setting_AodState` | `2` full, `1` partial, `0` off | पुरानी value वापस डालें (put the old value back) |
| `Setting_AodState_Local` | `1` on, `0` off | पुरानी value |
| `Setting_AodUserEnergySavingSet` | `0` energy-saving रोक हटाता है (clears the block) | पुरानी value |
| `panoramic_aod_enable` | `1` on, `0` off | `0` |
| `oplus_keyguard_panoramic_aod_support` | `1` on, `0` off | `0` |
| `oplus_keyguard_panoramic_aod_all_day_support` | `1` all day, `0` off | `0` |

Example (namespace पहले जाँचें / check the namespace first):
```
adb shell settings put secure panoramic_aod_enable 1
```
⚠️ अगर display hardware support न करे तो असर नहीं होगा, या battery ज़्यादा खर्च हो सकती है (no effect if the display can't do it, and it can use more battery).

### 6b. Glass blur in Control Center and live alerts 🔵 (experimental)
**हिंदी:** TrueColorOS के अनुसार ये debug properties blur खोलती हैं। ये restart पर अपने आप हट जाती हैं, यानी ये अस्थायी हैं।
**English:** Per TrueColorOS, these debug properties turn on blur. The ROM resets them at every boot, so they are temporary.
```
adb shell setprop debug.systemui.gaussblur_level 1
adb shell setprop debug.systemui.anim_level 1
```
असर देखने के लिए SystemUI restart या phone reboot चाहिए (needs a SystemUI restart or reboot to show, and reboot also clears them).
**Undo:** phone restart कीजिए (just restart the phone).

### 6c. Flagship animation level 🔵 (may not work over adb)
TrueColorOS key `persist.sys.oplus.anim_level` (`1` flagship, `2` midrange, `3` low end). `persist.sys.*` properties आमतौर पर adb shell से नहीं बदलतीं (usually can't be set from adb shell), इसलिए ये शायद न चले। Root वाला Magisk module (bluryy) यही बदलता है, जो यहाँ शामिल नहीं है।
```
adb shell getprop persist.sys.oplus.anim_level
```
पहले पढ़िए कि अभी क्या value है (read the current value first). ⚠️ गलत value से animation अटक सकती है; तब reboot या पुरानी value वापस डालें (a wrong value can make animations stutter; reboot or restore the old value).

### 6d. Shizuku-based tools OPPO/OnePlus users use 🔵
**हिंदी:** ये third-party apps हैं जो Shizuku (adb से चलने वाली permission service) से चलती हैं। Shizuku के लिए Developer options में "Disable system optimization" on करना पड़ता है।
**English:** Third-party apps that run through Shizuku (an adb-based permission service). Shizuku on ColorOS needs Developer options > "Disable system optimization" turned on.
- **Key Mapper (Expert Mode):** buttons remap करना, जैसे power button दो बार दबाकर camera (remap buttons, for example double-press power for camera).
- **InstallerX Revived:** open-source APK installer.

⚠️ चीनी unofficial sites से आने वाले tools (जैसे HeyTap Toolbox) से बचें या पहले file जाँचें (avoid tools from unofficial Chinese download sites, or check the file first).

### 6e. Leads not checked yet / जो अभी पढ़े नहीं गए
ये projects search में मिले, पर अभी पढ़े नहीं गए (found in search, not read yet):
- ColorOS-Region-Feature-Enabler: China/India वाले region features, जैसे iPhone call/notification sync और lock screen widgets (region-exclusive features). https://github.com/JKurtz97/ColorOS-Region-Feature-Enabler
- coloros-search-switcher: home screen swipe-down वाला search बदलना (change the home swipe-down search). https://github.com/Nielk74/coloros-search-switcher

---

## 7. What is left out on purpose

**हिंदी:** इस repo में ये चीज़ें जानबूझकर नहीं हैं:
- root, Magisk/KernelSU modules, bootloader unlock, temporary root
- firmware या system partitions में कुछ भी लिखना
- Telegram जैसी unofficial जगहों की system APKs (ये अक्सर दूसरे phone पर install नहीं होतीं, और data के लिए ख़तरा हो सकती हैं)
- कोई IP, port, pairing code या personal जानकारी

**English:** This repo leaves out on purpose:
- root, Magisk/KernelSU modules, bootloader unlocking, temporary root
- anything that writes firmware or system partitions
- system APKs from unofficial places like Telegram (they often won't install on another phone and can put your data at risk)
- any IP, port, pairing code or personal details

---

## 8. Sources

- OnePlus Shelf guide (gadgetstouse): https://gadgetstouse.com/blog/2025/12/05/enable-oneplus-shelf-feature/
- OnePlus Discover to Shelf (droidwin): https://droidwin.com/oneplus-disable-google-discover-and-replace-it-with-shelf/
- TrueColorOS (AOD, panoramic AOD, blur keys): https://github.com/thedeadunknown/TrueColorOS
- Termux official releases: https://github.com/termux/termux-app/releases
- ColorOS advanced settings, Shizuku tools (note.com): https://note.com/clean_ixia3492/n/n99d9f719140e
- bluryy (root module, listed only to explain 6c): https://github.com/Sairb1/bluryy

---

*Tested on: Realme 14 Pro+, ColorOS 17 (India), not rooted. Meant for Realme, OPPO and OnePlus phones on the oplus/ColorOS base. Last updated: Dec 31, 2026.*
