# Security Policy

## English

### Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues, pull requests, or discussions.

- **Public repositories (where enabled):** You may submit a report directly via GitHub's **Private Vulnerability Reporting** (**Security** tab -> **Report a vulnerability**).
- **Email (all repositories and organization-wide reports):** Send a private report to **security@climch.com** with `[SECURITY]` at the start of the subject line.

### What to Include

To help us triage and resolve your report quickly, please include:

- The affected repository, service, URL, or workflow;
- Clear steps to reproduce or a minimal proof of concept;
- The expected security impact;
- Any suggested remediation, if known.

### What Not to Do

- Do **not** publicly disclose suspected vulnerabilities before they are resolved.
- Do **not** include real customer data, production secrets, private keys, or live access tokens in your report—describe the finding without pasting sensitive material.

### Response Commitment

| Stage | Target |
| --- | --- |
| Acknowledgement of receipt | **48 hours** |
| Initial triage and severity assessment | **7 days** |
| Status updates | Weekly until resolved |

If you do not receive an acknowledgement within 48 hours, reply to your original message with `[SECURITY][NO ACK]` in the subject line.

### Supported Versions

Security fixes are applied to the default branch (`main`) and currently deployed production releases.

### Out of Scope

- Denial-of-service (DoS/DDoS) or volumetric stress testing;
- Social engineering or phishing;
- Third-party platforms and services, except where our own configuration is at fault.

---

## العربية

### الإبلاغ عن ثغرة أمنية

يُرجى **عدم** الإبلاغ عن الثغرات الأمنية عبر GitHub Issues أو Pull Requests أو النقاشات العامة.

- **المستودعات العامة (عند تفعيل الميزة):** يمكنك إرسال البلاغ مباشرة عبر ميزة **الإبلاغ الخاص عن الثغرات (Private Vulnerability Reporting)** من تبويب **Security** ثم **Report a vulnerability**.
- **البريد الإلكتروني (لجميع المستودعات والبلاغات على مستوى المؤسسة):** أرسل بلاغاً خاصاً إلى **security@climch.com** مع إضافة البادئة `[SECURITY]` في عنوان الرسالة.

### ما يجب إرفاقه في البلاغ

لمساعدتنا على الفرز والمعالجة بسرعة، يُرجى تضمين:

- المستودع أو الخدمة أو الرابط أو سير العمل المتأثر؛
- خطوات واضحة لإعادة الإنتاج أو إثبات مفهوم مبسّط؛
- الأثر الأمني المتوقع؛
- أي مقترح للإصلاح إن وجد.

### ما يجب تجنّبه

- لا تنشر تفاصيل الثغرات المشتبه بها علناً قبل معالجتها.
- لا تُضمّن في بلاغك بيانات عملاء حقيقية أو أسرار إنتاج أو مفاتيح خاصة أو رموز وصول فعلية؛ اكتفِ بوصف المشكلة دون لصق البيانات الحساسة.

### التزام الاستجابة

| المرحلة | الهدف |
| --- | --- |
| تأكيد الاستلام | **48 ساعة** |
| الفرز الأولي وتحديد الخطورة | **7 أيام** |
| تحديثات الحالة | أسبوعياً حتى المعالجة |

إذا لم تستلم تأكيداً خلال 48 ساعة، يُرجى الرد على رسالتك الأصلية مع إضافة `[SECURITY][NO ACK]` في عنوان الرسالة.

### الإصدارات المدعومة

تُطبَّق الإصلاحات الأمنية على الفرع الافتراضي (`main`) والإصدارات المنشورة حالياً في بيئة الإنتاج.

### خارج النطاق

- اختبارات حجب الخدمة (DoS/DDoS) أو اختبارات الضغط الكثيف؛
- الهندسة الاجتماعية أو التصيّد؛
- الخدمات والمنصات الخارجية، باستثناء ما يتعلق بإعداداتنا الخاصة.
