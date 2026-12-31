# LUMEN | لومِن

المستودع الرسمي لمصدر تطبيق LUMEN التعليمي.

## النشر
- ملف التطبيق الحالي محفوظ في `worker.js`.
- إعدادات Cloudflare Workers موجودة في `wrangler.toml`.
- ربط Cloudflare AI يستخدم binding باسم `AI`.
- النشر التلقائي مفعّل لفرع `main` عبر Cloudflare Workers Builds.

## تنبيه
أي تعديل على فرع `main` قد يؤدي إلى نشر نسخة جديدة على الإنتاج. اختبر التغييرات قبل دمجها.
