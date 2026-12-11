# 🏥 منصة الأعذار الطبية · Medical Excuses Platform

> نظام متكامل لرفع الأعذار الطبية الصادرة من **صحتي** والتحقق منها آليًا، مع لوحة تحليلات إحصائية لكشف التلاعب. بُني لـ **جامعة الحدود الشمالية**.

> 🔒 **الكود المصدري خاص.** هذا المستودع يشرح المشروع تقنيًا فقط.

---

## 📌 المشكلة

الأعذار الطبية في الجامعات تُراجع يدويًا: الطالب يرسل ملف PDF، والموظف يفتحه ويقارن التواريخ ويقرر. هذا الأسلوب بطيء، وما يكشف الملفات المعدّلة، ولا يرصد الأنماط المريبة مثل طبيب يصدر أعذار بشكل غير طبيعي، أو طالب يتكرر عذره قبل الإجازات.

## 💡 الحل

النظام يقلب المعادلة: **صحتي هي مصدر الحقيقة، والملف مجرد دليل.**

1. الطالب يختار المحاضرة من جدوله ويرفع العذر.
2. النظام يقرأ الملف (نص، جداول، QR، أو OCR للممسوح) ويستخرج بياناته.
3. يقارنها بسجل صحتي الرسمي.
4. يصدر قرارًا فوريًا (قبول أو رفض أو مراجعة) مع سبب مكتوب لكل فحص.
5. كل الأعذار تتجمع في لوحة تحليلات تكشف التلاعب إحصائيًا.

---

## 🏗️ هيكل النظام

```
config/        الإعدادات، الروابط، تنسيقات عربية
accounts/      المستخدمون، الأدوار، الصلاحيات، إلزام تغيير كلمة المرور
academics/     الكليات، المسارات، المقررات، الشعب، المواعيد، الاستيراد
providers/     المنشآت الصحية والأطباء
excuses/       الأعذار، قواعد القبول، رحلة الطالب، المراجعة، التطبيق على صحتي
analytics/     التحليلات الإحصائية وكشف التلاعب
verification/  قراءة PDF والتحقق من صحتي (حزمة مستقلة عن Django)
portal/        الواجهات المشتركة
```

> **قرار تصميمي:** وحدة `verification/` مستقلة تمامًا عن Django، وتشتغل كأداة سطر أوامر (`python -m verification`). هذا يسهّل اختبارها، ويخليها قابلة لإعادة الاستخدام في أي نظام ثاني.

---

## 📄 1) قراءة ملف العذر: `verification/pdf_reader.py` + `parser.py`

الملف ممكن يكون PDF نصي أو صورة ممسوحة، والنظام يتعامل مع الحالتين:

| الطبقة | الوصف |
|---|---|
| **استخراج النص** | عبر PyMuPDF مع تطبيع النص العربي |
| **استخراج الجداول** | قراءة صفوف الجداول مباشرة من الصفحة، لأن بيانات صحتي مرتبة كجدول |
| **قراءة رمز QR** | يُفك من صورة الصفحة (OpenCV + NumPy) |
| **OCR للملفات الممسوحة** | يُستخدم إذا كان PDF صورة بلا نص. يشتغل محليًا عبر **Apple Vision** بالعربي والإنجليزي، والملف **ما يُرسل لأي خدمة خارجية** |

بعدها `parser.py` يستخرج الحقول: رمز الإجازة، رقم الهوية، الاسم بالعربي والإنجليزي، المنشأة، الطبيب، فترة الإجازة، ونوع المستند. يتعامل مع صيغ تواريخ متعددة، ويستنتج تاريخ الإصدار من رمز الإجازة نفسه.

---

## 🔍 2) التحقق من صحتي: `verification/sehaty.py` + `browser_session.py`

صفحة الاستعلام العامة في seha.sa محمية بـ **reCAPTCHA**، و**النظام ما يتجاوزها**. بدلًا من ذلك صُمم على نمط **Backend Protocol** قابل للتبديل:

```python
class SehatyBackend(Protocol):
    def lookup(self, leave_code: str, national_id: str) -> LookupOutcome: ...
```

| الوضع | متى يُستخدم | كيف يشتغل |
|---|---|---|
| **ربط رسمي (API)** | بعد اتفاقية بين الجامعة وصحة/لين | قبول آلي بالكامل عبر متغيرات البيئة |
| **نتائج محفوظة** | العرض التجريبي | ملف JSON بالسجلات |
| **يدوي مسهّل** | الوضع الافتراضي | المراجع يحصل على الرمز والهوية وزر مباشر للاستعلام |

**نافذة استعلام دائمة** (`BrowserSession`): بدل ما تنفتح نافذة متصفح جديدة مع كل استعلام، النظام يفتح نافذة صحتي **وحدة تظل مفتوحة** (Playwright). الاستعلامات تدخل طابور على خيط واحد بالترتيب، والمراجع يضغط زر "استعلام" بنفسه (احترامًا لـ reCAPTCHA)، والصفحة تتابع حالة الطلب كل ثانيتين. وعلى السيرفر المنشور توجد أداة في شريط المفضلة (Bookmarklet) تسحب النتيجة من صفحة صحتي وترجعها للنظام.

**النتيجة تُحفظ كدليل لا يُعدّل** (`SehatyVerification`): الرمز، والهوية، والطبيب، والفترة، ومن استعلم ومتى، والرد الخام.

---

## ⚖️ 3) محرك القرار: `excuses/services.py` + `sehaty_flow.py`

كل عذر يمر بسلسلة فحوصات، وكل فحص يرجع `{name, passed, detail}`، فيكون القرار **قابلًا للتفسير بالكامل**:

| القرار | الشروط |
|---|---|
| ❌ **رفض آلي** | الإجازة غير موجودة في صحتي · تواريخ الملف تختلف عن صحتي (ملف معدّل) · الهوية لا تطابق الطالب · المحاضرة خارج فترة الإجازة · نفس الملف مرفوع من قبل (بصمة) · رمز الإجازة مستخدم لطالب آخر |
| 🟡 **مراجعة يدوية** | مشهد مراجعة بدل إجازة · صورة بدل PDF · تعذّر الاستعلام · اختلاف في الأسماء |
| ✅ **قبول آلي** | كل الفحوصات ناجحة |

**تفاصيل دقيقة:**
- **مطابقة الأسماء:** تطبيع ثم تشابه بعتبة 80%، لاختلاف كتابة الأسماء بين الأنظمة.
- **سماحية جغرافية:** يوم قبل الإجازة ويوم بعدها للمنشآت الصحية خارج رفحاء (وقت السفر).
- **صحتي تغلب الملف:** بعد الاستعلام، تواريخ العذر والطبيب تتحدث من صحتي، والمحاضرات المشمولة والقرار يُعاد حسابها. لكن **القرار البشري السابق لا يتغير**.
- **قفل المحاضرة:** المحاضرة تنقفل بمجرد الرفع، وتنفتح مرة ثانية إذا انرفض العذر.
- **مهلة الرفع:** 14 يومًا من تاريخ المحاضرة.

---

## 📊 4) لوحة التحليلات وكشف التلاعب: `analytics/services.py`

### مؤشرات الأداء
نسبة الحسم الآلي، نسبة الرفض، الأعذار لكل 100 طالب، وزمن المراجعة البشرية. ومعها: الاتجاه الأسبوعي، ومسار القرار، و**خريطة حرارية** (اليوم × الساعة)، والمقارنة بين الكليات، وتحليل المنشآت.

### تحليل الأطباء
- **Robust Z-score** مبني على الوسيط والانحراف المطلق، فما يتأثر بالقيم المتطرفة نفسها، لكشف الحجم الشاذ.
- **تحليل باريتو:** كم طبيب يصدر 80% من الأعذار؟
- **مؤشر التركّز HHI.**
- **درجة خطورة من 0 إلى 100** مع **أسباب مكتوبة**: الحجم الشاذ، التكرار لنفس الطلاب، نسبة التزوير، تمديد نهاية الأسبوع، الدفعات اليومية، والتنسيق الجماعي.

### تحليل الطلاب
عدد الأعذار، ونسبة الغياب بعذر، والطبيب الأكثر إصدارًا لأعذار الطالب وحصته منها، ودرجة خطورة.

### العلاقات
رصد العلاقات المتكررة بين طبيب وطالب، مع إمكانية وضع الطبيب تحت المتابعة، وتصدير CSV.

المنهجية الإحصائية الكاملة معروضة داخل النظام في صفحة **"منهجية التحليل"**.

---

## 📥 5) استيراد بيانات الجامعة: `academics/importer.py`

يقرأ ملفات **Banner** كما تُصدّر من نظام الجامعة (CSV أو Excel):
- **الأعمدة تُعرف بأسمائها لا بترتيبها**، ولكل حقل أكثر من اسم محتمل (Aliases).
- يفهم صيغ الأيام العربية مثل "الأحد الإثنين"، والأوقات مثل "0800 - 0940".
- **معاينة قبل الحفظ**، و**إعادة الاستيراد ما تكرر شيئًا** (Idempotent).
- يبني المسارات تلقائيًا من عمود الكلية، ويربط كل طالب بمساره حسب شعبه: من عنده شعبة في مسار المستجدين يتبع لجنة المستجدين، وغيره يتبع لجنة كليته.

---

## 🔐 الأمان والصلاحيات

- **الأدوار:**
  - طالب
  - عضو لجنة: يشوف أعذار طلاب مسارات لجانه **فقط**
  - مدير عام
- **إلزام تغيير كلمة المرور** عند أول دخول، مع إدخال رقم الهوية، عبر `FirstLoginMiddleware`.
- **بصمة الملفات** لمنع إعادة رفع نفس العذر.
- **OCR محلي بالكامل**، فلا تخرج أي بيانات صحية من السيرفر.
- **أسرار البيئة** في متغيرات، مع إعدادات إنتاج مستقلة عن التطوير.

---

## 🛠️ التقنيات

| الطبقة | التقنيات |
|---|---|
| Backend | Python 3.12 · Django · Gunicorn |
| Database | PostgreSQL (الإنتاج) · SQLite (التطوير) |
| Document Processing | PyMuPDF · OpenCV · NumPy · Apple Vision OCR (Swift) |
| Automation | Playwright |
| Data Import | CSV · Excel (Banner exports) |
| UI | Django Templates · IBM Plex Sans Arabic · هوية الجامعة |
| DevOps | Docker · start.sh (migrate + seed + gunicorn) |

---

## 🇬🇧 English Summary

A **medical-excuse verification platform** for Northern Border University. Sehhaty (the national health app) is treated as the source of truth, and the uploaded file is only evidence.

**Document pipeline:** PyMuPDF text and table extraction, QR decoding with OpenCV, and local Apple Vision OCR for scanned PDFs. Files are never sent to an external OCR service. A field parser handles multiple date formats.

**Verification:** a pluggable `SehatyBackend` protocol supports an official API, recorded results, or an assisted manual mode. The public lookup's reCAPTCHA is respected and never bypassed. A single persistent Playwright window serves lookups through a thread-safe queue. Every lookup is stored as tamper-evident evidence.

**Decision engine:** explainable per-check verdicts. Requests are auto-rejected for tampered dates, ID mismatch, reused files or reused leave codes, sent to manual review for images, name mismatches or failed lookups, and auto-accepted when every check passes. It uses fuzzy name matching, a geographic grace period and lecture locking.

**Fraud analytics:** robust z-scores, Pareto analysis and the HHI concentration index. Each doctor and student gets a 0–100 risk score with written reasons, alongside a weekday × hour heatmap and doctor–student relationship mining.

**Data import:** Banner CSV/Excel exports are read by column name with aliases, previewed before saving, and imported idempotently.

**Stack:** Django · PostgreSQL · PyMuPDF · OpenCV · Playwright · Apple Vision · Docker

---

👤 **Omar Alenezi** · [@omaralenezi52](https://github.com/omaralenezi52)
🔒 Source code is private. Contact me for a demo or code access.
