# Overdue invoice reminders

A small business sends an invoice and then forgets it. The polite first reminder turns into an awkward final one, because nobody is tracking who is how late.

I built the thing that does the tracking: it reads the invoice list, drops anything paid or not due yet, counts the days late, picks the reminder tier (1-13 days, 14-29, 30+), and writes the Arabic message with the amount, the due date and the days late filled in.

Two versions from one set of rules: a Node script with no dependencies, and an importable n8n workflow. The workflow's Code node and the script are tested against each other. If they ever disagree, the test fails.

Seven tests: every tier boundary, day counting across a month boundary, money formatting, skipping paid invoices, and ordering the most-late first.

Script and workflow: https://github.com/eslamkaram-eg/invoice-reminders

---

## عربي

مشروع صغير بيبعت الفاتورة وبعدين ينساها. أول تذكير مؤدب بيتحول لآخر تذكير محرج، لأن مفيش حد متابع مين متأخر كام يوم.

عملت الحاجة اللي بتتابع: بتقرأ قايمة الفواتير، تشيل المدفوع واللي لسه مايحلّش، تحسب أيام التأخير، تختار درجة التذكير (١-١٣ يوم، ١٤-٢٩، ٣٠+)، وتكتب الرسالة بالعربي وفيها المبلغ وتاريخ الاستحقاق وعدد الأيام.

نسختين من نفس القواعد: سكربت Node بدون مكتبات، وworkflow قابل للاستيراد في n8n. الـCode node والسكربت متختبرين ضد بعض — لو اختلفوا الاختبار بيفشل.

سبع اختبارات: حدود كل درجة، عدّ الأيام عبر حدود الشهر، تنسيق الفلوس، تخطي المدفوع، وترتيب الأكثر تأخرًا أولًا.

السكربت والـworkflow: https://github.com/eslamkaram-eg/invoice-reminders
