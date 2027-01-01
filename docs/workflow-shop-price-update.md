# shop-price-update

**عربي:** من تكاليف المورّد الجديدة وتغيير الأسعار لملف استيراد مفحوص: هامش الربح، وملف فيه القديم والجديد لكل قطعة تغيّرت.

**English:** From new supplier costs and a price change to a checked import file, with margin flags and a file of old and new values for every changed item.

بيقبل ملف المورّد CSV أو Excel، وأسماء أعمدة المتجر متل ما هي، وبيوقف إذا العملات مخلوطة.

Takes the supplier list as CSV or Excel, keeps your shop's own column names, and stops if currencies are mixed.

تصدير منتجات Shopify بينقرأ لحاله، وبينبّه إذا سعر المقارنة ما عاد أعلى من السعر.

A Shopify product export is recognised by itself, and a compare-at price no longer above the price is flagged.

سطر المجموع ما بيدخل ملف الرفع، وبينقال إنو انشال.

Total lines are kept out of the import file, and the report says so.

Skills used / السكيلز المستخدمة: [csv-import-check](csv-import-check.md), [price-update](price-update.md), [margin-check](margin-check.md), [csv-formula-guard](csv-formula-guard.md), [csv-diff](csv-diff.md)
