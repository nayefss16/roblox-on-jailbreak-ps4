<p align="center">
  <img src="sce_sys/pic1.png" alt="Hydroid PS4 — تشغيل روبلوكس على PS4 مهكّر" width="100%" style="border-radius: 12px;" />
</p>

<p align="center">
  <img src="sce_sys/icon0.png" alt="أيقونة Hydroid PS4" width="110" />
</p>

<h1 align="center">Hydroid PS4 — تشغيل روبلوكس على بلايستيشن 4 مهكّر (v03.16)</h1>

<p align="center">
  <strong><a href="README.md">🇺🇸 English README</a></strong> &nbsp;|&nbsp; <strong>🇸🇦 العربية</strong>
</p>

<p align="center">
  <a href="https://github.com/nayefss16/roblox-on-jailbreak-ps4/releases/latest">
    <img src="https://img.shields.io/badge/الإصدار-v03.16%20فولكن%20نيتف-006C35?style=for-the-badge&logo=playstation&logoColor=white" alt="الإصدار v03.16" />
  </a>
  <a href="https://discord.gg/y4hvKHYe2">
    <img src="https://img.shields.io/badge/Discord-انضم%20للسيرفر-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="انضم لسيرفر الدسكورد" />
  </a>
  <img src="https://img.shields.io/badge/المحرك-Native%20Vulkan-E65100?style=for-the-badge&logo=vulkan&logoColor=white" alt="Native Vulkan" />
  <img src="https://img.shields.io/badge/المنصة-PS4%20GoldHEN-003791?style=for-the-badge" alt="PS4 GoldHEN" />
  <img src="https://img.shields.io/badge/صناعة%20سعودية-Saudi%20Made%20🇸🇦-006C35?style=for-the-badge" alt="صناعة سعودية" />
</p>

> [!NOTE]
> **ملف PKG واحد فقط — بدون أي Kernel Payload خارجي:** يشتغل **Hydroid PS4** بالكامل على أي PS4 مهكّر بـ GoldHEN (مختبر فعلياً على فيرموير **9.60** و**12.50** و**13.52**) بدون الحاجة لإرسال بايلود من الجوال أو الكمبيوتر بعد كل ريستارت، وبدون تسجيل دخول PSN.

مشروع (**مغلق المصدر — تطوير نايف / nayefss16**) لتشغيل عميل **Roblox Android (`x86_64`) الرسمي** مباشرة على **PlayStation 4 (OrbisOS / GoldHEN)** عبر محرك **Native Vulkan** الخالص.

> **تنبيه:** هذه الصفحة مخصصة للتحميلات الرسمية (`.pkg`) والشرح واستقبال البلاغات فقط. لا يتم تضمين ملفات روبلوكس داخل البكج — عند أول تشغيل يقوم التطبيق بتحميل وفك ضغط ملفات روبلوكس الرسمية تلقائياً على السوني.

---

## المجتمع والدعم الفني

- **سيرفر الدسكورد الرسمي:** [https://discord.gg/y4hvKHYe2](https://discord.gg/y4hvKHYe2) — انضم للتحديثات السريعة، المساعدة في التثبيت، تجربة النسخ الجديدة، والدردشة مع اللاعبين (عرب وأجانب)!
- **البلاغات والمشاكل:** افتح [Issue هنا](https://github.com/nayefss16/roblox-on-jailbreak-ps4/issues) أو أرسلها في روم **#bug-reports** في الدسكورد مع رابط `dpaste` (من زر **إرسال اللوق للمطور** في اللانشر).

---

## أبرز مميزات تحديث `v03.16` (فولكن نيتف خالص)

- **Native Vulkan خالص 100%:** تشغيل روبلوكس مباشرة على Vulkan بعد حذف OpenGL/Zink وFrame Generation بالكامل لتقليل حجم البكج بـ ~9 MB وتوفير الرام (`49.6 MB`).
- **لانشر PS4 حديث بالعربي والإنجليزي:** يوفر التحكم في الجودة (`Ultra Low` / `Low` / `Medium` / `High`)، مسافة الرؤية، حد الفريمات (`60` / `30`)، وضع التحكم، اللغة، فحص التحديثات، وإرسال اللوق بضغطة زر.
- **تحميل تلقائي لملفات Roblox `x86_64`:** في أول تشغيل فقط، يحمّل التطبيق ملفات روبلوكس الرسمية ويفك ضغطها تلقائياً على السوني بدون الحاجة لنقلها يدوياً بالـ FTP.
- **حفظ تسجيل الدخول + ميزة Quick Sign-In (كود 6 أرقام):** سجّل دخولك بكود الـ 6 أرقام من قائمة **الأدوات والحساب**، أو بـ QR، أو باليوزر والباسورد — ويبقى حسابك محفوظ تلقائياً بعد إغلاق وإعادة فتح اللعبة.
- **صوت PS4 أصلي:** تعريف صوت كامل بجودة `48 kHz` ستيريو.
- **دعم DualShock 4 + الماوس والكيبورد USB + كيبورد PS4:** استجابة كاملة لليد والماوس والكيبورد مع دعم إعادة الاتصال التلقائي وكيبورد النظام.
- **استقرار طويل وخروج نظيف من السوني:** إصلاح كراش الـ 10–15 دقيقة، تنقل سلس بين المابات بدون كراش، وخروج فوري عبر **زر PS ← إغلاق التطبيق** أو **`L1 + R1 + OPTIONS`**.

---

## طريقة التثبيت والتشغيل

1. حمّل أحدث ملف `.pkg` (`v03.16`) من صفحة **[Releases](https://github.com/nayefss16/roblox-on-jailbreak-ps4/releases/latest)**.
2. ثبّت البكج على جهازك عبر **GoldHEN Package Installer** (`Title ID: CUSA99901`).
3. تأكد أن البلايستيشن متصل بالإنترنت، ثم شغّل **Hydroid PS4 v3**:
   - عدّل الإعدادات واللغة من اللانشر ثم اضغط **`X`** على **تشغيل روبلوكس (Play Roblox)**.
   - في أول تشغيل فقط، سيحمّل التطبيق ملفات Roblox `x86_64` ويفك ضغطها تلقائياً.
   - سجّل دخولك بسهولة من **الأدوات والحساب ← تسجيل الدخول السريع (Quick Sign In)** أو من داخل اللعبة مباشرة.

---

## أزرار واختصارات مهمة

| الاختصار | الوظيفة |
|---|---|
| **`زر PS ← إغلاق التطبيق`** | خروج نظيف لقائمة السوني |
| **`L1 + R1 + OPTIONS`** | خروج فوري ونظيف لقائمة السوني |
| **`L1 + مثلث (Triangle)`** | فتح كيبورد البلايستيشن الرسمي للكتابة في الشات أو البحث |
| **ماوس وكيبورد USB** | يعمل مباشرة (اختر `Auto` أو `Mouse & KB` من اللانشر) |

---

## مسار الملفات على البلايستيشن (`/data/hydroid/`)

- `/data/hydroid/game/` — ملفات Roblox `x86_64` المحمّلة تلقائياً.
- `/data/hydroid/cookie.txt` و `/data/hydroid/user.txt` — جلسة تسجيل الدخول المحفوظة تلقائياً (يمكن مسحها من **الأدوات ← تسجيل الخروج**).
- `/data/hydroid/files/hydroid_settings.ini` — إعدادات اللانشر.
- `/data/hydroid/android.log` و `/data/hydroid/crash.log` — سجلات التشخيص (تقدر ترفعها مباشرة بزر **إرسال اللوق للمطور** في اللانشر).

---

<p align="center">
  <strong>صُنع بكل فخر في المملكة العربية السعودية 🇸🇦 — تطوير <a href="https://github.com/nayefss16">نايف (nayefss16)</a></strong>
</p>
