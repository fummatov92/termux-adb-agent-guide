# 📱 Android UI Automation (Ilovalarni Boshqarish Qo'llanmasi)

Ushbu qo'llanma **Termux Ubuntu (`agy`)** agentiga `adb shell` orqali telefondagi istalgan ilovani ochish, ekranni o'qish va tugmalarni bosish imkonini beradi.

## 1. Ekranni Ko'rish (2 Usul)

### A) UI Elementlari daraxti (`uiautomator` — Eng Aniq va Tez)
Ekrandagi barcha tugma matnlari va aniq `[x1,y1][x2,y2]` koordinatalarini XML ko'rinishida olish:
```bash
adb shell uiautomator dump /sdcard/ui.xml && adb shell cat /sdcard/ui.xml
```
*(Markaziy nuqtani topish uchun: `x = (x1 + x2) / 2`, `y = (y1 + y2) / 2`).*

### B) Skrinshot (`screencap` — Vizual tahlil uchun)
```bash
adb exec-out screencap -p > /tmp/screen.png
```
Keyin agent `/tmp/screen.png` ni `read_file` bilan ko'rib, qayerda nima borligini aniqlaydi.

## 2. Ilovalarni Ochish va Boshqarish
```bash
# Ilova paket nomini topish
adb shell pm list packages | grep -i '<ilova_nomi>'

# Ilovani ishga tushirish
adb shell monkey -p <package_name> -c android.intent.category.LAUNCHER 1

# Hozir ekranda qaysi ilova ochiqligini ko'rish
adb shell dumpsys window | grep -E 'mCurrentFocus|mFocusedApp'
```

## 3. Bosish, Surish va Matn Yozish
```bash
# Ekranga bosish (X, Y)
adb shell input tap <X> <Y>

# Uzoq bosib turish (masalan 800 ms)
adb shell input swipe <X> <Y> <X> <Y> 800

# Pastga / tepaga aylantirish (scroll)
adb shell input swipe 500 1500 500 500 300

# Matn yozish (bo'sh joylar %s bilan yoki tirnoq ichida)
adb shell input text "Salom"

# Tizim tugmalari: Orqaga (4), Uy (3), Enter (66)
adb shell input keyevent 4
```

## 4. Qat'iy Xavfsizlik Cheklovlari
- **Taqiqlangan amallar:** Bank ilovalari, pul o'tkazmalari, parol/SMS tasdiqlash, tizim sozlamalarini o'chirish yoki fayllarni butunlay yo'q qilish (`rm -rf`) amallarini **foydalanuvchi aniq tasdiqlamaguncha** bajarma.
- **Har bir bosishdan keyin tekshiruv:** Tugma bosilgach `1-2` soniya kutib, yangi `uiautomator dump` yoki `screencap` bilan natijani tasdiqla.

## 5. Antigravity Mobile App bilan Ulash (`--remote-control`)
Telefonda o'rnatilgan rasmiy **Antigravity Mobile** ilovasidan Ubuntu ichidagi `agy` ni boshqarish uchun:
```bash
# Ubuntu ichida (agy login qilingan Google akkaunt ilovada ham ochiq bo'lsin):
agy --remote-control --dangerously-skip-permissions
```
*(Eslatma: `proot-distro` da `systemd` bo'lmagani uchun `remote-control start` daemoni o'rniga bevosita `agy --remote-control` ishlatiladi).*
