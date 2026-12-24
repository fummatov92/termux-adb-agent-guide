# Termux + Ubuntu (`proot-distro`) + ADB Agent Guide

Ushbu repozitoriy Android qurilmada **Termux → Ubuntu (`proot-distro`) → Antigravity CLI (`agy`)** muhitida ishlaydigan AI agent uchun rasmiy qo'llanma va ishchi yo'riqnomalar to'plamidir.

## 🎯 Asosiy Maqsad
Foydalanuvchi telefonda qo'lda fayl qidirib, `mv` / `cp` buyruqlarini yozib o'tirmasdan:
1. Agentga oddiy tilda topshiriq beradi (masalan: *"Yuklangan faylni topib, kerakli ilova/o'yinning `Android/data` papkasiga joylashtir"*).
2. **Agentning o'zi** `adb shell` (UID `2000` / `shell` huquqi) orqali Android fayl tizimini tekshiradi, kerakli faylni topadi, zaxira nusxa oladi va maqsadli papkaga ko'chiradi.

## 🏗️ Muhit Arxitekturasi
```text
[Foydalanuvchi] ──► [proot-distro Ubuntu: agy CLI]
                          │
                          ▼ (127.0.0.1:5037)
                    [Termux ADB Server]
                          │
                          ▼ (Wireless Debugging / TCP)
              [Android adbd (UID 2000 / shell)]
                          │
                          ▼
       [/sdcard/Android/data/ & /sdcard/Android/obb/]
```

## 📚 Hujjatlar Ro'yxati
- **[AGENT_PLAYBOOK.md](AGENT_PLAYBOOK.md)** — AI agent uchun qat'iy ish tartibi, xavfsizlik qoidalari va tayyor `adb` buyruqlari.
- **[UI_AUTOMATION.md](UI_AUTOMATION.md)** — Ilovalarni ochish, ekranni o'qish (`uiautomator` / `screencap`), bosish (`input tap`) va `--remote-control` qo'llanmasi.
- **[ADB_SETUP.md](ADB_SETUP.md)** — Termux, `proot-distro` Ubuntu va Wireless Debugging ni bir marta sozlash qo'llanmasi.
- **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** — Ulanish uzilishi, `Permission denied` va `MIUI/HyperOS` muammolari yechimi.
