# repo-release-check

**عربي:** فحص مستودع git قبل الإصدار أو النشر: أسرار بالملفات المحفوظة، ملفات ما لازم تنرفع، ملفات كبيرة بالتاريخ، أرقام إصدار مش متطابقة، README ناقص، وملاحظات TODO، مع مسودة ملاحظات الإصدار. ما بيغيّر شي بالمستودع ولا بيشغّل الاختبارات.

**English:** Checks what is committed before a release: secrets, files that should not be tracked, large files in history, version numbers that disagree, a thin README and leftover notes, plus draft release notes. It changes nothing and does not run your tests.

وبينبّه إذا رقم الإصدار سبق واتعلّم بـ tag، أو ما في ملفات اختبار.

It also flags a version number that is already tagged, and notes when there are no test files.

بينبّه على ملفات أسرار (متل .env) انشالت بس لسا موجودة بتاريخ المستودع. بيشوف أسماء الملفات بس.

Flags secret-type files (such as .env) that were removed but are still in the history. File names only.

Skills used / السكيلز المستخدمة: [secret-scan](secret-scan.md), [git-tracked-check](git-tracked-check.md), [git-big-files](git-big-files.md), [version-check](version-check.md), [readme-check](readme-check.md), [todo-scan](todo-scan.md), [license-header-check](license-header-check.md), [changelog-draft](changelog-draft.md)
