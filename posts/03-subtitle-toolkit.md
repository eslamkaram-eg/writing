# Subtitle toolkit

A subtitle file arrives 1.5 seconds late on every line, three cues sit on screen for eight seconds, and the Arabic punctuation jumps to the wrong end of the line on some players. Fixing that by hand in a text editor takes an hour and goes wrong.

One tool now does seven things to SRT and VTT files:

1. Shift the whole timeline.
2. Split long cues and give each piece its share of the time.
3. Merge cues that are too close together.
4. Add a right-to-left mark to Arabic lines.
5. Convert between SRT and VTT.
6. Report reading speed per cue.
7. Flag overlaps and cues that read too fast.

It exists twice from the same rules: a Python command line script and a browser page, so the file never leaves the machine.

Seven tests pass, including an SRT to VTT round trip that returns every timestamp and every line character for character. Splitting a 7 second cue into 5 seconds and 1.1 seconds leaves the total timeline unchanged.

Tool: https://eslamkaram-eg.github.io/subtitle-toolkit/
Code: https://github.com/eslamkaram-eg/subtitle-toolkit

---

## عربي

ملف ترجمة بيوصل وكل سطر متأخر ثانية ونص، وثلاث جمل قاعدين على الشاشة تمانية ثواني، والعلامات العربية بتقفز لآخر السطر في مشغلات معينة. الإصلاح بالإيد في محرر نصوص بياخد ساعة وبيغلط.

أداة واحدة بقت بتعمل سبع حاجات لملفات SRT وVTT:

١. تزحزح التوقيت كله.
٢. تقسّم السطر الطويل وتدّي كل جزء حقه من الزمن.
٣. تدمج السطور القريبة جدًا.
٤. تحط علامة RTL للسطور العربية.
٥. تحوّل بين SRT وVTT.
٦. تحسب سرعة القراءة لكل سطر.
٧. تنبّه على التداخل والسطور السريعة.

موجودة مرتين من نفس القواعد: سكربت Python على سطر الأوامر، وصفحة في المتصفح، فالملف مايسيبش الجهاز.

سبعة اختبارات ناجحة، منها رايح جاي من SRT لـVTT بيرجع كل توقيت وكل سطر حرف بحرف. وتقسيم سطر ٧ ثواني لـ٥ و١.١ ما بيغيّرش إجمالي الزمن.

الأداة: https://eslamkaram-eg.github.io/subtitle-toolkit/
الكود: https://github.com/eslamkaram-eg/subtitle-toolkit
