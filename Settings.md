# مرحله ۹ — تنظیمات پنل

تاپ‌بار مثل 3x-ui: CPU / RAM، تم روشن/تیره، FA/EN، Restart، Update.

1. **نشست هم‌زمان** — ۱ تا ۱۰ دستگاه؛ اضافه قطع می‌شود.
2. **DNS تونل** — حداکثر ۴ IP.
3. **کلید مشترک L2TP** — فقط L2TP؛ IKEv2 عوض نمی‌شود.
4. **دامنه IKEv2 / L2TP** — دامنه ذخیره می‌شود حتی اگر certbot شکست بخورد. فقط `leftid` روی `conn IKEv2-EAP`. xl2tpd ری‌استارت نمی‌شود.
5. **به‌روزرسانی** — معادل `sudo multivpn update`.
6. **لاگ** — journalctl پنل / xray / hysteria / mtg / nginx.
7. **بکاپ / بازیابی** — zip شامل `users.json`، ترافیک، `config.json`. فایل `ipsec.secrets` داخلش نیست.
8. **ری‌استارت پنل** — فقط سرویس وب؛ تونل IKEv2 قطع نمی‌شود.
9. تم و زبان روی login هم کار می‌کنند.
10. **اتصال هوشمند — مدل (اختیاری)** — Gateway URL + API key + model از پنل AIaaS ابر آروان (OpenAI-compatible). رتبه بدون کلید هم کار می‌کند. جزئیات: [اتصال هوشمند](Smart).

![تنظیمات](images/settings.png)
