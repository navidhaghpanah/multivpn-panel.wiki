# مرحله ۶ — VLESS Reality، VMess، Shadowsocks، HTTP

همه داخل `panel-shadowsocks.service` (xray-core). تیک مربوط را روی کاربر روشن کن؛ QR و لینک در صفحه کاربر / کلاینت.

## VLESS Reality + vision
1. پورت TCP **8443** (nginx روی 443 می‌ماند). گواهی دامنه لازم نیست.
2. کلید x25519 اولین بار که پنل کانفیگ را می‌نویسد ساخته می‌شود.
3. لینک‌های قدیمی VLESS+TLS می‌شکنند؛ UUID همان است — لینک Reality جدید را بگیر.
4. کلاینت: v2rayN / v2rayNG / Streisand / Hiddify، نوع VLESS، security Reality، flow `xtls-rprx-vision`، SNI `www.microsoft.com`.

## VMess WS+TLS
1. پورت TCP **2053**، path `/vmess`.
2. فقط اگر گواهی Let’s Encrypt دامنه موجود باشد inbound ساخته می‌شود.
3. کلاینت: VMess، network ws، TLS on، path `/vmess`، host/SNI دامنه.

## Shadowsocks 2022
1. متد `2022-blake3-aes-128-gcm`، یک پورت از **8388** به بالا برای هر کاربر.
2. کلاینت: Shadowsocks-2022 با همان کلید و پورت پنل.

## HTTP proxy
1. پورت TCP **10809**، بدون TLS.
2. User/pass همان پنل. در مرورگر یا سیستم: HTTP proxy = دامنه:10809.
