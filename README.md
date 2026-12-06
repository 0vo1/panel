<div dir="rtl" align="right">

# Aral

**پنل مدیریت اتصال، چند‌هسته‌ای و تک‌پورت** — Xray + sing-box + مجموعهٔ کامل پروکسی تلگرام، با اسکنر آی‌پی تمیز و رابط کاربری صنعتی تک‌رنگ.
`v2.0.0` · Node 20+ · Docker

---

## داخل این پنل چه چیزهایی است؟

| بخش | توضیح |
| :--- | :--- |
| **دو هسته** | Xray-core و sing-box با مدیریت یک‌کلیکی؛ هر تغییر کانفیگ از نو ساخته و با `xray -test` / `sing-box check` اعتبارسنجی می‌شود |
| **دستور پخت پروتکل** | VLESS (WS / HTTPUpgrade / XHTTP / gRPC / REALITY / خام)، VMess، Trojan، Shadowsocks 2022 و AEAD، AnyTLS، ShadowTLS v3، Hysteria2، TUIC، WireGuard |
| **پروکسی تلگرام** | MTProto واقعی با FakeTLS (mtg)، SOCKS5، پراکسی وب/HTTP و لینک‌های آمادهٔ `tg://` و `t.me` |
| **کاربران** | جدول جستجو‌پذیر، سهمیه، انقضا، محدودیت IP، صفر کردن مصرف، تعویض کلید و پنل اختصاصی هر کاربر |
| **اشتراک** | پنج فرمت: لینک خام، base64، کانفیگ کامل Xray، کانفیگ کامل sing-box، YAML کلش/میهومو — یک لینک، همهٔ روش‌های فعال |
| **تنظیم آسان** | سه پروفایل ایران‌محور که شبکه را تحلیل می‌کنند، پروتکل‌ها را می‌چینند و لینک آماده تحویل می‌دهند |
| **مسدودسازی روی سرور** | تبلیغات، فیشینگ/بدافزار و تورنت روی خود سرور بسته می‌شوند — بدون تنظیم اضافه روی دستگاه کاربر |
| **اسکنر آی‌پی تمیز** | رنج CIDR را می‌گردد و فقط آدرس‌هایی را نگه می‌دارد که سه پروب پشت‌سرهم VLESS-over-WS را با پاسخ ۲۰۴ رد کنند |
| **ویرایش آزاد** | کانفیگ کامل Xray و sing-box را می‌توان دستی ویرایش کرد؛ اگر هسته رد کند، پنل خودکار برمی‌گردد |
| **تحویل** | QR، صفحهٔ اختصاصی کاربر (`/u/<token>`)، هدر `Subscription-Userinfo` |
| **آمار** | شمارش مصرف هر کاربر از API آمار Xray، نمودار ترافیک، رویدادها، مصرف پروکسی‌ها |
| **نگه‌داری** | پشتیبان/بازیابی JSON، گزارش زندهٔ هر هسته، ری‌استارت خودکار، هشدار خطای کانفیگ |

---

## هویت بصری

رابط بر پایهٔ پالت **INK / WASH** ساخته شده است: طیف خنثی خاکستری از `#0D0D0D` تا `#FAFAFA`، بدون گرادیان رنگی، بدون نئون و بدون رنگ تزئینی. عمق با اختلاف روشنایی، لایه‌بندی سطوح، حاشیهٔ ظریف و تایپوگرافی ساخته می‌شود. توکن‌ها به‌صورت معنایی تعریف شده‌اند و هر دو حالت تاریک و روشن از همان پالت تغذیه می‌شوند.

- سایدبار ناوبری گروه‌بندی‌شده (اصلی / شبکه / سیستم) + نوار وضعیت زندهٔ هسته‌ها
- شعاع گوشه ۸ تا ۱۲ پیکسل، انیمیشن‌های کوتاه، حالت‌های Hover / Focus / Disabled یکدست
- دو‌زبانه (فارسی / انگلیسی) و واکنش‌گرا

---

## واترمارک و آدرس‌های رسمی

نام پنل **Aral** است. در تمام رابط، خروجی کانفیگ‌ها، اشتراک‌ها و فایل‌های کلاینت فقط یک واترمارک وجود دارد:

```
Aral 🌐
```

آدرس‌های رسمی که در پنل و فایل‌های تولیدشده درج می‌شوند:

| مورد | آدرس |
| :--- | :--- |
| تلگرام | <https://t.me/AralDev> |
| کانال تلگرام پنل | <https://t.me/AralPanel> |
| گروه تلگرام | <https://t.me/Aral_panel> |
| یوتیوب | <https://youtube.com/@Aral-Dev> |
| گیت‌هاب | <https://github.com/Aral-Dev> |

---

## نصب

### داکر

```bash
docker build -t aral .
docker run -d --name aral \
  -p 8080:8080 -p 8443:8443 \
  -e PORT=8080 -e DATA_DIR=/data \
  -v $PWD/data:/data \
  aral
```

### اجرای مستقیم

```bash
npm install
PORT=8080 DATA_DIR=./data NL_TCP_PORT=8443 npm start
```

سپس `http://localhost:8080` را باز کنید؛ در نخستین اجرا همان صفحه فرم ساخت حساب مدیر است.

## متغیرهای محیطی

| متغیر | پیش‌فرض | توضیح |
| :--- | :--- | :--- |
| `PORT` | `8080` | پورت HTTP پنل |
| `NL_TCP_PORT` | `8443` | پورت مالتی‌پلکسر TCP (REALITY، SS، AnyTLS، MTProto، SOCKS5، HTTP) |
| `DATA_DIR` | `/data` | مسیر دادهٔ پایدار؛ فایل `aral.json` و کانفیگ‌ها اینجا ذخیره می‌شوند |
| `NL_XRAY_BIN` / `NL_SINGBOX_BIN` / `NL_MTG_BIN` | `/app/bin/...` | مسیر باینری‌های هسته |
| `NL_MAX_USERS` | `0` | سقف اختیاری تعداد کاربر؛ `0` یعنی بدون سقف |
| `NL_STATS_INTERVAL_MS` | `20000` | فاصلهٔ شمارش ترافیک |
| `NL_LOG_LINES` | `400` | تعداد خط نگه‌داری‌شدهٔ لاگ هر هسته |
| `NL_TELEGRAM_CONTACT` | `https://t.me/AralDev` | آدرس پشتیبانی در پنل |
| `RAILWAY_PUBLIC_DOMAIN` / `RAILWAY_TCP_PROXY_*` | — | اگر روی Railway اجرا شود، خودکار خوانده می‌شوند |

---

## معماری

```
client ──https──► :8080  ──►  Node panel
                              ├── /              پنل
                              ├── /api, /sub, /u  API و اشتراک
                              └── /nl-<id>        reverse-proxy به اینباند WS/XHTTP/gRPC

client ──tcp───►  :8443  ──►  Multiplexer
                                ├── TLS ClientHello + SNI ─► REALITY / AnyTLS / ShadowTLS / FakeTLS(mtg)
                                ├── 0x05                   ─► SOCKS5
                                ├── CONNECT / GET          ─► HTTP proxy
                                └── هر چیز دیگر            ─► MTProto (obfuscated2)
```

- کد مالتی‌پلکسر: [`src/proxy/mux.js`](src/proxy/mux.js)
- تشخیص SNI: [`src/proxy/sni.js`](src/proxy/sni.js)
- توضیح کامل: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

---

## مسیرهای اشتراک

| مسیر | خروجی |
| :--- | :--- |
| `/sub/<token>` | base64 — سازگار با v2rayNG / NekoBox |
| `/sub/<token>/links` | فهرست خام لینک‌ها |
| `/sub/<token>/xray` | کانفیگ کامل کلاینت Xray |
| `/sub/<token>/singbox` | کانفیگ کامل کلاینت sing-box |
| `/sub/<token>/clash` | YAML برای Mihomo / Clash Verge |
| `/u/<token>` | صفحهٔ اختصاصی کاربر: حجم، انقضا، QR و لینک‌ها |

---

## ساختار پروژه

```
src/
  index.js boot.js runtime.js        نقطهٔ ورود و ران‌تایم
  http/ api.js server.js             API پنل و سرو HTTP
  config/ xray.js singbox.js certs   سازندهٔ کانفیگ هسته‌ها
  proxy/ mux.js sni.js mtproto.js    مالتی‌پلکسر و پروکسی‌ها
  railynx.js                         اسکنر آی‌پی تمیز (سمت سرور)
  links.js subs.js store.js          لینک، اشتراک، ذخیره‌سازی
  catalog.js routing.js iran.js      پروتکل‌ها، قواعد، تحلیل شبکه
public/
  index.html app.js style.css        پنل
  portal.html                        صفحهٔ کاربر
  extra.css sprite.svg fonts/        اجزای رابط
```

## اعتبارها

- هسته‌ها: Xray-core، sing-box، mtg
- دادهٔ قواعد ایران: [Chocolate4U](https://github.com/Chocolate4U)
- روش اسکن آی‌پی تمیز و منطق سه‌پروبی: [CuteMeowl/Railynx](https://github.com/CuteMeowl/Railynx)

## مجوز

نرم‌افزار اختصاصی است؛ شرایط استفاده در [`LICENSE`](LICENSE) آمده است.

</div>
