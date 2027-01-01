# project-handover

**عربي:** فحص المشروع قبل التسليم: مفاتيح مسرّبة، أسماء الملفات، روابط مكسورة، خلايا CSV الخطرة، تعليقات ومحتوى مخفي بملفات Office، نسخ المكتبات، والأحرف المخفية بالكود.

**English:** Checks a project before handover: leaked keys, file names, broken links, risky CSV cells, comments and hidden content in Office files, unpinned dependencies and hidden characters in code.

التقرير بيعرض المشاكل أول، والملفات النضيفة معدودة بسطر. ما بيفحص تاريخ Git.

The report leads with problems and counts clean files in one line. Git history is not searched.

وبيعرض الإعدادات اللي الكود بيقراها و .env.example ما بيذكرها.

It also lists settings the code reads that .env.example does not name.

بيقرأ أسماء الملفات جوّا ملفات zip، وبينبّه إذا فيها ملف أسرار أو مفتاح أو تاريخ Git.

Reads the file names inside zip files, and flags environment files, keys or Git history in them.

Skills used / السكيلز المستخدمة: [filename-portability](filename-portability.md), [md-link-check](md-link-check.md), [env-example-guard](env-example-guard.md), [csv-formula-guard](csv-formula-guard.md), [html-prepublish](html-prepublish.md), [secret-scan](secret-scan.md), [docx-send-check](docx-send-check.md), [xlsx-send-check](xlsx-send-check.md), [pptx-send-check](pptx-send-check.md), [pin-check](pin-check.md), [hidden-char-check](hidden-char-check.md)
