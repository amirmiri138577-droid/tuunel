# تونل معکوس TCP بین VPS و Railway

این پروژه یک تونل معکوس احراز‌شده می‌سازد. روی VPS، `agent.js` به‌صورت خروجی به TCP Proxy روی Railway وصل می‌شود و هر اتصال ورودی را به سرویس محلی، مثلاً `127.0.0.1:2087`، منتقل می‌کند. روی Railway نیز یک پنل HTTP برای مشاهده وضعیت تونل وجود دارد.

## معماری

`Client -> Railway TCP Proxy -> server.js -> agent.js روی VPS -> 127.0.0.1:2087`

Railway طبق مستندات رسمی، برای TCP Proxy یک دامنه و پورت عمومی تولید می‌کند و ترافیک `domain:port` را به پورت داخلی سرویس می‌فرستد. دامنه HTTP پنل با TCP Proxy یکی نیست.

## استقرار روی Railway

1. این پوشه را در یک مخزن Git قرار دهید و در Railway به‌عنوان یک Service از روی GitHub وصل کنید؛ یا با Dockerfile همین پوشه را Deploy کنید.
2. در Variables این مقادیر را تنظیم کنید:

```text
TUNNEL_TOKEN=یک-رشته-تصادفی-بلند-حداقل-۳۲-کاراکتر
ADMIN_PASSWORD=رمز-قوی-برای-پنل
TCP_PORT=7000
MAX_CONNECTIONS=100
```

3. برای سرویس، دامنه HTTP بسازید تا پنل در دسترس باشد.
4. در Settings > Networking > TCP Proxy، پورت داخلی `7000` را ثبت کنید. Railway یک مقدار شبیه زیر می‌دهد:

```text
roundhouse.proxy.rlwy.net:15140
```

`roundhouse.proxy.rlwy.net` و `15140` را برای agent استفاده کنید. پورت عمومی Railway معمولاً با `7000` متفاوت است.

## استقرار agent روی VPS

پیش‌نیاز: Node.js نسخه 20 یا جدیدتر.

```bash
mkdir -p /opt/railway-tunnel
cp agent.js agent.example.json /opt/railway-tunnel/
cd /opt/railway-tunnel
cp agent.example.json agent.json
nano agent.json
node agent.js
```

نمونه `agent.json`:

```json
{
  "railwayHost": "roundhouse.proxy.rlwy.net",
  "railwayPort": 15140,
  "token": "همان-TUNNEL_TOKEN-روی-Railway",
  "targetHost": "127.0.0.1",
  "targetPort": 2087,
  "reconnectMs": 3000
}
```

برای اجرای دائمی با systemd:

```ini
[Unit]
Description=Railway reverse TCP tunnel agent
After=network-online.target
Wants=network-online.target

[Service]
WorkingDirectory=/opt/railway-tunnel
ExecStart=/usr/bin/node /opt/railway-tunnel/agent.js
Restart=always
RestartSec=3
User=root

[Install]
WantedBy=multi-user.target
```

فایل را در `/etc/systemd/system/railway-tunnel.service` ذخیره کنید و سپس:

```bash
systemctl daemon-reload
systemctl enable --now railway-tunnel
journalctl -u railway-tunnel -f
```

## استفاده برای Node پاسارگاد

در کلاینت یا کانفیگ مقصد، به‌جای IP و پورت مستقیم VPS، از این endpoint استفاده کنید:

```text
roundhouse.proxy.rlwy.net:15140
```

پروتکل و TLS باید مطابق نرم‌افزاری باشد که روی پورت 2087 شما گوش می‌دهد. این تونل محتوای ترافیک را تغییر نمی‌دهد و فقط TCP را عبور می‌دهد.

## پنل

پنل روی دامنه HTTP سرویس Railway قرار می‌گیرد. رمز `ADMIN_PASSWORD` را وارد کنید تا وضعیت اتصال agent و تعداد اتصال‌های فعال دیده شود. مسیر health نیز `/health` است.

## نکات امنیتی و عملیاتی

- `TUNNEL_TOKEN` و `ADMIN_PASSWORD` را در Git commit نکنید.
- پورت 2087 را فقط روی `127.0.0.1` یا فایروال محدودشده نگه دارید؛ agent برای همین حالت طراحی شده است.
- این نسخه یک agent فعال برای هر Railway service نگه می‌دارد؛ اگر agent جدید وصل شود، قبلی قطع می‌شود.
- Railway TCP Proxy برای این کاربرد هزینه، سقف ترافیک و سیاست‌های خودش را دارد؛ قبل از استفاده سنگین آن‌ها را بررسی کنید.
- این پروژه یک reverse TCP forwarder عمومی نیست: فقط مقصد ثابت و از قبل تنظیم‌شده روی VPS را در اختیار اتصال‌های ورودی می‌گذارد.
