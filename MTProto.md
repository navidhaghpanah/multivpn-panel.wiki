# مرحله ۸ — MTProto (تلگرام)

Xray ورودی mtproto ندارد. Sidecar **mtg** مثل 3x-ui، پورت TCP **3128**، FakeTLS (پیش‌فرض `cloudflare.com`).

1. تیک MTProto روی کاربر.
2. همه کاربران فعال همان `tg://proxy?server=DOMAIN&port=3128&secret=...` را می‌بینند (یک secret برای پنل).
3. در تلگرام لینک را باز کن → Connect.
4. سرویس: `panel-mtg.service`. اگر binary نبود، `sudo multivpn update` یا دوباره `install.sh`.
