# مرحله ۴ — IKEv2

پیشنهادی. UDP `500/4500`. گواهی Let’s Encrypt. تیک `ikev2_enabled` روی کاربر.

## ویندوز
1. از پنل ZIP ویندوز را دانلود کن یا `Install-IKEv2.bat` را Run as administrator بزن.
2. Settings → Network → VPN → IKEv2 → Connect.
3. User/pass همان کاربر پنل. Server / Remote ID = دامنه.
4. اگر RasMan خطای ۱۰۶۲ داد: `Check-Windows.bat`. استک خراب ویندوز با این اسکریپت تعمیر نمی‌شود.

## آیفون
1. فایل `IKEv2.mobileconfig` را باز کن → Settings → Profile Downloaded → Install.
2. یا دستی: نوع IKEv2، Server و Remote ID دامنه، Local ID خالی، Certificate: None.
3. هشدار Not Signed عادی است.

## اندروید
1. اپ **strongSwan VPN Client**، نوع **IKEv2 EAP (Username/Password)**.
2. سامسونگ داخلی: **IKEv2/IPSec MSCHAPv2** — نه PSK و نه RSA.
