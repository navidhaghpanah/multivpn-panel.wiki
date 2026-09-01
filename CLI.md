# مرحله ۲ — آپدیت و CLI

بعد از نصب، از هر مسیر:

```bash
sudo multivpn update     # git fetch main، کپی پنل، extra protocols، ری‌استارت GUI — IKEv2 قطع نمی‌شود
sudo multivpn status     # پنل / nginx / strongSwan / xl2tpd / xray / hysteria / mtg
sudo multivpn restart
sudo multivpn logs -n 80
sudo multivpn uninstall  # دادهٔ کاربر در /etc و /var/lib می‌ماند
```

1. `update` فایل‌های پنل را از `main` می‌آورد و `EXTRA_ONLY=1 bash install.sh` را برای mtg و ufw می‌زند — xl2tpd را ری‌استارت نمی‌کند.
2. اگر پنل قدیمی است و دستور `multivpn` نیست: `sudo bash scripts/multivpn install-cli`.
3. از خود GUI هم Update / Logs / Restart در تاپ‌بار هست.
