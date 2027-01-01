# subtitle-delivery

**عربي:** من ملف ترجمة مسودة لمجلد تسليم: تصليح الترميز والتوقيت وسرعة القراءة بدون تغيير الكلام، توحيد الأسماء، فحص القراءة والمطابقة مع النص، وكشف الترجمة يلي طالعة وقت السكوت، وملفات SRT و VTT ونص كامل.

**English:** From a draft subtitle file to a delivery folder: encoding and timing repair, reading-speed fitting without changing words, consistent names, readability and script checks, a search for captions sitting over silence when the video is given, then SRT, VTT and a transcript.

المدخل SRT أو VTT.

The draft can be SRT or VTT.

## شو ما بيعمل / What it will not do

ما بيترجم وما بيبعت شي، وملفك الأصلي ما بيتغيّر. الكلام ما بيتغيّر إلا تصليح الحروف المخربطة وقائمة الأسماء يلي بتعطيه ياها. وما بيقدر يتأكد إنو الكلام مطابق للصوت.

Does not translate or send, and leaves your file unchanged. Words change only to repair garbled letters and by the spelling list you give. It cannot check that the words match the sound.

**التجربة:** اختبارات آلية وتجربة وحدة على بيانات مصنوعة. لسا ما انجرّب على ملف حقيقي من زبون.

**Tested:** automated tests and one trial run on made-up data. Not yet tried on a real customer's file.

Skills used / السكيلز المستخدمة: [mojibake-fix](mojibake-fix.md), [srt-repair](srt-repair.md), [srt-glossary-check](srt-glossary-check.md), [srt-caption-check](srt-caption-check.md), [srt-script-match](srt-script-match.md), [srt-vtt-convert](srt-vtt-convert.md), [srt-transcript](srt-transcript.md)
