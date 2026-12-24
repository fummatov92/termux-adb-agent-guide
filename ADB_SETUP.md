# ⚙️ Termux + Ubuntu + Wireless ADB Sozlash Qo'llanmasi

## 1. Telefonda Dasturchi Sozlamalari (Bir Marta)
1. **Dasturchi sozlamalari** ni yoqing.
2. Quyidagilarni yoqilgan holda saqlang:
   - **USB orqali nosozlik tuzatish** (*USB debugging*)
   - **USB nosozlik tuzatish (Xavfsizlik sozlamalari)** *(MIUI / HyperOS da majburiy)*
   - **adb avtorizatsiyasini bekor qilishni faolsizlantirish** *(ulanish 7 kundan keyin uzilmasligi uchun)*
   - **Wi-Fi orqali debagging** (*Wireless debugging*)

## 2. Asosiy Termux'da O'rnatish
```bash
pkg update && pkg upgrade -y
pkg install android-tools proot-distro -y
proot-distro install ubuntu
```

## 3. Wireless ADB ga Ulanish (Termux'da)
1. Agar birinchi marta ulanayotgan bo'lsangiz (**Qurilmani ulanish kodi orqali ulash**):
```bash
adb pair <IP>:<PAIR_PORT>
```
*(Ekrandagi 6 xonali kodni kiriting).*

2. Asosiy portga ulaning:
```bash
adb connect <IP>:<ADB_PORT>
adb devices
```

## 4. Ubuntu (`proot-distro`) Ichida `agy` va `adb`
```bash
proot-distro login ubuntu
apt update && apt install -y curl android-tools-adb unzip
curl -fsSL https://antigravity.google/cli/install.sh | bash
export PATH="$HOME/.local/bin:$PATH"
agy login
```

## 5. Agentni Ishga Tushirish
Ubuntu ichida `adb devices` qurilmani ko'rsatayotganini tekshirib, agentni ishga tushiring:
```bash
agy --dangerously-skip-permissions
```
Keyin agentga ushbu repozitoriy havolasini bering — u `AGENT_PLAYBOOK.md` ni o'qib barcha qoidalarni o'zi tushunib oladi.
