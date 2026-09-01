# مرحله ۵ — L2TP / IPsec PSK

UDP `1701` + PSK از تنظیمات پنل. همان user/pass IKEv2. تیک **L2TP** روی کاربر باید روشن باشد. xl2tpd با عوض کردن دامنه ری‌استارت نمی‌شود.

## ویندوز
1. Settings → Network → VPN → Add a VPN connection.
2. Type: **L2TP/IPsec with pre-shared key**.
3. Server name: دامنه پنل.
4. Pre-shared key: کلید مشترک L2TP از Settings.
5. User name / Password: همان حساب پنل.
6. Connect.

## آیفون / آیپد
1. Settings → VPN → Add VPN Configuration → **L2TP**.
2. Server: دامنه.
3. Account / Password: کاربر پنل.
4. Secret: همان PSK.
5. Send All Traffic: On.

## اندروید
1. Network → VPN → Add → نوع **L2TP/IPSec PSK**.
2. Server address: دامنه.
3. IPSec pre-shared key: PSK پنل.
4. Username / password: کاربر پنل.

PSK را از Settings → کلید مشترک L2TP عوض می‌کنی؛ کلاینت‌های L2TP باید PSK جدید بزنند. IKEv2 عوض نمی‌شود.
