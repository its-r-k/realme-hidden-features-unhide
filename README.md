# Realme Hidden Features Unhide (ColorOS, no root)

**हिंदी:** Realme 14 Pro+ (ColorOS 17, India build, बिना root) पर छिपे या बंद features खोलने के तरीके। हर feature के साथ command, वो क्या करता है, और undo (वापस पहले जैसा करने की command) लिखी है। सब कुछ adb से होता है, जो Termux में phone पर ही चलता है, कोई computer नहीं चाहिए।

**English:** Ways to unlock or unhide hidden features on a Realme 14 Pro+ (ColorOS 17, India build, not rooted). Every item has the command, what it does, and how to undo it. Everything runs through adb from Termux on the phone itself, no computer needed.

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

1. [Setup: adb in Termux over wireless debugging](#1-setup-adb-in-termux-over-wireless-debugging)
2. [Two tips that save time](#2-two-tips-that-save-time)
3. [Shelf on the left swipe page instead of Google Discover ✅](#3-shelf-on-the-left-swipe-page-instead-of-google-discover-)
4. [Re-enabling disabled system packages 🟡](#4-re-enabling-disabled-system-packages-)
5. [Hidden settings tweaks 🟡](#5-hidden-settings-tweaks-)
6. [OnePlus users' tweaks, not yet tested on Realme 🔵](#6-oneplus-users-tweaks-not-yet-tested-on-realme-)
7. [What is left out on purpose](#7-what-is-left-out-on-purpose)
8. [Sources](#8-sources)

---

## 1. Setup: adb in Termux over wireless debugging

**हिंदी:** phone अपने आप से ही wireless debugging पर जुड़ता है।
**English:** The phone connects to itself over wireless debugging.

1. **Developer options चालू करें / Turn on Developer options:** Settings > About device > Version > "Build number" पर 7 बार tap करें (tap Build number 7 times).
2. **Wireless debugging चालू करें / Turn on Wireless debugging:** Settings > Additional settings > Developer options > Wireless debugging.
3. **Termux में adb install करें / Install adb in Termux:**
   ```
   pkg update
   pkg install android-tools
   ```
4. **Pair करें / Pair:** Wireless debugging में "Pair device with pairing code" खोलें। Split screen या floating window में Termux खोलकर (open Termux side by side):
   ```
   adb pair <IP>:<PAIRING_PORT>
   ```
   फिर वहाँ दिखा 6 अंकों का code डालें (type the 6-digit code shown).
5. **Connect करें / Connect:** Wireless debugging वाले main screen पर जो IP और port दिखे (this port is different from the pairing port):
   ```
   adb connect <IP>:<PORT>
   adb devices
   ```
   `device` लिखा दिखे तो जुड़ गया (if it says `device`, you are connected).

> **हिंदी:** Wireless debugging बंद-चालू करने पर port बदल जाता है, तब फिर से `adb connect` करना होगा।
> **English:** The port changes whenever wireless debugging is toggled, so run `adb connect` again.

---

## 2. Two tips that save time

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

## 4. Re-enabling disabled system packages 🟡

**हिंदी:** `pm list packages -d` में ये packages बंद (disabled) मिले। इन्हें वापस चालू करने की commands एक-एक करके दी गईं। 🟡 हर एक का नतीजा अभी पक्का नहीं लिखा गया।
**English:** These packages showed up as disabled in `pm list packages -d`. Commands to turn them back on were given one by one. 🟡 The result of each is not confirmed yet.

बंद packages देखने के लिए (list disabled packages):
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

### 6a. Always On Display and panoramic (full-screen) AOD 🔵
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
- ColorOS advanced settings, Shizuku tools (note.com): https://note.com/clean_ixia3492/n/n99d9f719140e
- bluryy (root module, listed only to explain 6c): https://github.com/Sairb1/bluryy

---

*Device used: Realme 14 Pro+, ColorOS 17 (India), not rooted. Last updated: Dec 31, 2026.*
