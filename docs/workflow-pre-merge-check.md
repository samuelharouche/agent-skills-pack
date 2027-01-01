# pre-merge-check

**عربي:** فحص أولي للفرع قبل الدمج: بيدوّر بس بالسطور الجديدة عن كلمات سر ومفاتيح، وعلامات تعارض الدمج، ووقفات الـ debugger، واختبارات محصورة بواحد، وملفات ما بتنقرأ، وبينبّه على دالة انشالت ولسا مستعملة، وبيرتّب الملفات للمراجعة. مش بديل عن قراءة الكود ولا بيشغّل الاختبارات.

**English:** A first check of a branch before merging: it looks only at added lines for passwords and keys, merge conflict markers, debugger stops, focused tests and files that do not parse, points out removed functions that are still used, and orders the files for review. It does not replace reading the code and does not run tests.

بيدوّر كمان على كلمات السر والمفاتيح يلي انشالت بـ commit لاحق بس لسا موجودة بتاريخ الفرع.

Also finds passwords and keys removed in a later commit but still in the branch history.

Skills used / السكيلز المستخدمة: [secret-scan](secret-scan.md)
