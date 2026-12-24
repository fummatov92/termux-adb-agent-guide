# 🛠️ Muammolar va Yechimlar (Troubleshooting)

## 1. `Permission denied` (`/sdcard/Android/data/` ichida)
- **Sabab:** Oddiy `cp`/`mv` Termux'ning o'z UID sida ishlayapti, `adb shell` ishlatilmagan.
- **Yechim:** Buyruqlarni albatta `adb shell "..."` orqali bajaring (u `UID 2000 / shell` huquqida ishlaydi).

## 2. `error: no devices/emulators found` yoki `offline`
- **Sabab:** Telefon qayta yoqilgan (`reboot`) yoki Wi-Fi tarmog'i o'zgargan — Android xavfsizlik uchun Wireless Debugging ni o'chirgan.
- **Yechim:**
  1. Telefonda **Wi-Fi orqali debagging** ni qayta yoqing.
  2. Termux'da `adb connect <IP>:<YANGI_PORT>` bering.

## 3. `proot-distro` Ubuntu ichida `adb devices` bo'sh chiqsa
- **Sabab:** ADB serveri tashqi Termux'da ishga tushmagan yoki ikkita alohida server to'qnashgan.
- **Yechim:** Tashqi Termux oynasida `adb start-server && adb connect <IP>:<PORT>` qiling, Ubuntu ichida esa qayta `adb devices` tekshiring (ikkalasi ham `127.0.0.1:5037` orqali ulanadi).

## 4. MIUI / HyperOS da `adb shell` yozishga ruxsat bermasa
- **Yechim:** **Dasturchi sozlamalari** da **USB nosozlik tuzatish (Xavfsizlik sozlamalari)** va **Ruxsatlarni kuzatishni o'chirish** yoqilganini tekshiring.
