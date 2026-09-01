# مرحله ۱ — نصب

روی **Ubuntu 22.04 / 24.04**. دامنه را از قبل به IP سرور بده.

1. پورت‌ها را باز کن: TCP `80/443`، UDP `500/4500/1701`، TCP `8443/2053/10809/3128`، UDP `443`، TCP/UDP `8388–8888`.
2. کلون و نصب:
   ```bash
   git clone https://github.com/navidhaghpanah/multivpn-panel.git
   cd multivpn-panel
   sudo bash install.sh
   ```
   یا از پکیج Release: فایل `nh-multivpn-1.2.0.tar.gz` را باز کن و همان `sudo bash install.sh`.
3. نصب رنگی است (طلایی NH، سبز OK). برای خاموش کردن رنگ: `NO_COLOR=1`.
4. سؤال‌ها به ترتیب: Domain، IP، Email (Let’s Encrypt، می‌تواند خالی باشد)، PSK مربوط به **L2TP** (۱۲–۱۲۸ نویسه امن)، User/Pass پنل (رمز پنل حداقل ۱۲)، اولین کاربر VPN (اختیاری؛ رمز ۱–۱۲۸، بدون `"`).
5. غیرتعاملی:
   ```bash
   sudo DOMAIN=vpn.example.com PUBLIC_IP=1.2.3.4 PSK=YourLongPskHere \
     PANEL_USER=admin PANEL_PASS='ChangeMe' VPN_USER=user1 VPN_PASS='ChangeMe' \
     NONINTERACTIVE=1 bash install.sh
   ```
6. بعد از «nasb tamom shod»: مرورگر `https://دامنه` — ورود با user پنل.
7. CLI روی سرور است: `sudo multivpn status`.

نصب کامل xl2tpd را هم راه می‌اندازد؛ L2TP از همان اول روی استک است.
