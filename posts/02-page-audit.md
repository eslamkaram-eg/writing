# A page audit that found a real bug

Accessibility and SEO problems are invisible until someone complains: an image with no alt text, a date field with no label, an Arabic page that says lang="en" so a screen reader reads it with the wrong voice. Reviewing that by hand on every page is the first thing that gets skipped when a deadline moves.

I built a command line tool that checks fourteen of those in one run: title, language, direction, viewport, heading structure, image alt text, form labels, button names, link text, meta description, Open Graph tags, charset and page size.

Each rule is one line and carries a level. Critical fails the run, warning does not, so the exit code works in CI.

Then I ran it on my own live booking app. It found a real bug: the date picker has no label at all. That field had been in production for weeks and I had looked at the page many times.

Five tests run against two fixture pages, one clean and one deliberately broken.

Code: https://github.com/eslamkaram-eg/page-audit

---

## عربي

مشاكل الوصول والـSEO مش بتبان إلا لما حد يشتكي: صورة من غير alt، حقل تاريخ من غير label، صفحة عربية مكتوب فيها lang="en" فقارئ الشاشة يقراها بصوت غلط. ومراجعة ده بإيدك في كل صفحة أول حاجة بتتأجل لما الديدلاين يقرب.

عملت أداة سطر أوامر بتفحص ١٤ حاجة في مرة واحدة: العنوان، اللغة، الاتجاه، الـviewport، ترتيب العناوين، alt للصور، labels للحقول، أسماء الأزرار، نص اللينكات، وصف الميتا، وسوم Open Graph، الترميز، وحجم الصفحة.

كل قاعدة سطر واحد وليها مستوى: critical بيفشّل التشغيل، وwarning لأ، فكود الخروج ينفع في CI.

وبعدين شغلتها على تطبيق الحجز بتاعي أنا. لقيت باج حقيقي: حقل التاريخ مفيهوش label خالص. الحقل ده كان شغال على النت أسابيع وأنا بصّيت على الصفحة مرات كتير.

خمس اختبارات على صفحتين تجريبيتين، واحدة نضيفة وواحدة متكسرة بقصد.

الكود: https://github.com/eslamkaram-eg/page-audit
