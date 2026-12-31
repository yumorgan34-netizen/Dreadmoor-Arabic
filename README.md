<div dir="rtl" align="center">

# تعريب DREADMOOR — DREADMOOR

تعريب عربي كامل لِـ **DREADMOOR** (Steam AppID 3629430): القوائم والإعدادات والقصة والحوارات والرسائل بالعربية، مع تشكيل عربي وترتيب بصري (RTL) داخل واجهة اللعبة.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Dreadmoor-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.0**](https://github.com/yumorgan34-netizen/Dreadmoor-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Dreadmoor-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Dreadmoor-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

**DREADMOOR** لعبة رعب وبقاء على محرك Unreal Engine 5 (IoStore). يعرّب هذا المشروع 5,742 نصًا من أصل 5,809 إلى العربية الفصحى: القوائم والإعدادات والقصة والحوارات والرسائل.

| | |
|---|---|
| **اللعبة** | DREADMOOR |
| **المعرّف على Steam** | [3629430](https://store.steampowered.com/app/3629430) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unreal Engine 5 (IoStore) |
| **الإصدار** | v1.0.0 — 2026-12-31 |
| **"نصوص معرّبة"** | 5,742 من 5,809 نصًا (تغطية كاملة للنصوص المعروضة) |
| **حجم حزمة ZIP** | 8.0 م.ب (8,396,352 بايت) |
| **صيغة التوزيع** | لانشر مستقل `DREADMOORArabic.exe` + حزمة ZIP |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات والقصة والحوارات ورسائل اللعب.
- **بناء حاوية IoStore مساعدة:** لعبة UE5 IoStore تتجاهل `_P.pak` وحده، لذلك يكتب التعريب `Dreadmoor-Windows_P.utoc` و`_P.ucas` بجانب `_P.pak` داخل مجلد `Content/Paks` (تُحذف عند الإزالة).
- **خطوط عربية داخل اللعبة:** 47 ملف `.ufont` تُستبدل بخط **Vazirmatn** داخل الحزمة لتفادي المربعات.
- **لانشر عربي مستقل:** يكتشف نسخة Steam تلقائيًا، يتحقق من ملفات الحزمة، يأخذ نسخة احتياطية، يثبّت التعريب، ويزيله بضغطة.
- لا يلمس ملفات الحفظ أو تقدم اللاعب، ولا يحتاج Python ولا اتصالًا بالإنترنت.

## قبل التثبيت

- نسخة أصلية من **DREADMOOR** على Steam (رقم اللعبة 3629430) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت أو الإزالة.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة. إن جرّبت تعريبًا قديمًا فأزله أولًا.

## التثبيت

1. نزّل الحزمة `DREADMOOR_ar_v1.0.0.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `DREADMOORArabic.exe`.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. اضغط **«ثبّت التعريب»**، ثم افتح اللعبة واستمتع بالعربية.

### بديل بسطر الأوامر

```bat
DREADMOORArabic.exe --check     --game "مسار مجلد اللعبة"
DREADMOORArabic.exe --install   --game "مسار مجلد اللعبة"
DREADMOORArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

## الإزالة والاستعادة

- من اللانشر: اضغط **«أزل التعريب»** — يعيد اللعبة إلى حالتها الأصلية من النسخة الاحتياطية.
- أو Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

## التحقق من الحزمة

```bat
certutil -hashfile DREADMOOR_ar_v1.0.0.zip SHA256
```

البصمة في `SHA256SUMS.txt`: `b8209f89eb369e5c66253d16b90a56c89645d37b761204da4c9c3afdd39e6ee2`

## ملاحظات

- أغلق اللعبة تمامًا قبل التثبيت أو الإزالة.
- بعد أي تحديث للعبة من Steam قد تتغيّر ملفاتها؛ أعد تثبيت الحزمة أو حدّثها عند الحاجة.
- اللانشر لا يحتاج Python ولا اتصالًا بالإنترنت، ولا يرسل أي بيانات.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.

## الحقوق

- **اللعبة:** DREADMOOR — جميع الحقوق لأصحابها ومطوّريها وناشريها.
- **التعريب والقناة:** The Missing Level — ألعبني بالعربي.
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.

التفاصيل الكاملة في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **DREADMOOR** (Steam AppID 3629430, Windows, Unreal Engine 5 / IoStore): menus, settings, story, dialogue and in-game messages — 5,742 of 5,809 strings translated into Modern Standard Arabic. The patch ships `Dreadmoor-Windows_P.pak` (Arabic text + 47 `.ufont` font faces rebuilt with Vazirmatn) plus a minimal companion IoStore container (`_P.utoc`/`_P.ucas`) required by UE5. A standalone Arabic launcher (`DREADMOORArabic.exe`) detects the Steam install, backs up, installs, verifies and removes the patch. No save files are touched; no Python or network connection is required. Unofficial fan localization by The Missing Level. All game assets and names belong to their owners.
