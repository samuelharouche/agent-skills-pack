# Agent Skills Pack

**عربي:** سكيلز لوكلاء الذكاء الاصطناعي (صيغة SKILL.md). هذا الريبو فيه شرح كل سكيل ومهامه. ملفات السكيلز نفسها مش موجودة هون.

**English:** Skills for AI agents, in the SKILL.md format. This repository describes each skill and its tasks. The skill files themselves are not included.

## Workflows / سير العمل

| Workflow | شو بيعمل | What it does |
|---|---|---|
| [shop-price-update](docs/workflow-shop-price-update.md) | تحديث أسعار المتجر | Shop price update |
| [mailing-list-prep](docs/workflow-mailing-list-prep.md) | تجهيز لائحة الإرسال | Mailing list preparation |
| [overdue-followup](docs/workflow-overdue-followup.md) | متابعة الفواتير المتأخرة | Overdue invoice follow-up |
| [subtitle-delivery](docs/workflow-subtitle-delivery.md) | تسليم ملفات الترجمة | Subtitle delivery |
| [talk-to-short](docs/workflow-talk-to-short.md) | من فيديو حكي لشورت جاهز | Talking video to reviewed short |
| [release-preflight](docs/workflow-release-preflight.md) | فحص ما قبل نشر المحتوى | Content pre-publish check |
| [project-handover](docs/workflow-project-handover.md) | فحص قبل تسليم المشروع | Project handover check |
| [long-to-shorts](docs/workflow-long-to-shorts.md) | من فيديو طويل لشورتس | Long video to shorts |
| [repo-release-check](docs/workflow-repo-release-check.md) | فحص المستودع قبل الإصدار | Repository release check |
| [pre-merge-check](docs/workflow-pre-merge-check.md) | فحص الفرع قبل الدمج | Pre-merge check |
| [site-prepublish](docs/workflow-site-prepublish.md) | فحص الموقع قبل النشر | Website pre-publish check |
| [bilingual-delivery](docs/workflow-bilingual-delivery.md) | تسليم ترجمة بلغتين | Two-language subtitle delivery |
| [podcast-episode](docs/workflow-podcast-episode.md) | تجهيز حلقة بودكاست | Podcast episode preparation |

## Skills / السكيلز

| Skill | شو بيعمل | What it does |
|---|---|---|
| [shorts-qa-gate](docs/shorts-qa-gate.md) | فحص الفيديو القصير قبل النشر | Checks a short video before publishing |
| [idea-to-tickets](docs/idea-to-tickets.md) | من فكرة لمهام مرتبة ومثبتة | Idea to ordered, verified tickets |
| [skill-shipcheck](docs/skill-shipcheck.md) | فحص السكيل قبل بيعه | Checks a skill before selling it |
| [srt-caption-check](docs/srt-caption-check.md) | فحص ملف الترجمة | Checks subtitle files |
| [payout-reconcile](docs/payout-reconcile.md) | مطابقة المبيعات مع الدفعات | Matches sales with payouts |
| [claim-ledger](docs/claim-ledger.md) | ربط كل معلومة بمصدرها | Ties each claim to its source |
| [env-example-guard](docs/env-example-guard.md) | فحص ملفات الإعداد والأسرار | Checks env example files |
| [md-link-check](docs/md-link-check.md) | فحص الروابط المكسورة | Finds broken Markdown links |
| [contact-dedupe](docs/contact-dedupe.md) | كشف جهات الاتصال المكررة | Finds duplicate contacts |
| [json-diff-safe](docs/json-diff-safe.md) | مقارنة JSON بدون كشف القيم | Compares JSON without showing values |
| [ics-check](docs/ics-check.md) | فحص ملف دعوة التقويم | Checks calendar invite files |
| [html-prepublish](docs/html-prepublish.md) | فحص صفحة قبل النشر | Checks a web page before publishing |
| [csv-formula-guard](docs/csv-formula-guard.md) | حماية ملفات CSV من المعادلات | Guards CSV files against formulas |
| [filename-portability](docs/filename-portability.md) | فحص أسماء الملفات | Checks file names across systems |
| [invoice-math-check](docs/invoice-math-check.md) | تدقيق حساب الفاتورة | Recalculates invoices |
| [youtube-metadata-check](docs/youtube-metadata-check.md) | فحص عناوين ووصف الفيديو | Checks video titles and descriptions |
| [video-topic-dedupe](docs/video-topic-dedupe.md) | منع تكرار المواضيع | Stops repeated video topics |
| [asset-license-ledger](docs/asset-license-ledger.md) | سجل رخص الصور والصوت | Tracks media licences |
| [narration-timing-check](docs/narration-timing-check.md) | تقدير مدة التعليق الصوتي | Estimates narration length |
| [thumbnail-check](docs/thumbnail-check.md) | فحص الصورة المصغّرة | Checks video thumbnails |
| [action-items-check](docs/action-items-check.md) | متابعة مهام الاجتماعات | Checks meeting action items |
| [srt-draft](docs/srt-draft.md) | مسودة ترجمة من النص | Drafts subtitles from a script |
| [loudness-fix](docs/loudness-fix.md) | ظبط مستوى الصوت | Fixes video loudness |
| [safe-zone-preview](docs/safe-zone-preview.md) | معاينة المناطق المغطاة | Previews covered screen areas |
| [silence-trim](docs/silence-trim.md) | قص السكتات | Cuts long pauses |
| [vertical-reframe](docs/vertical-reframe.md) | تحويل الفيديو لعمودي | Reframes video to vertical |
| [caption-burn](docs/caption-burn.md) | طبع الترجمة عالفيديو | Burns subtitles into video |
| [hook-check](docs/hook-check.md) | فحص بداية الفيديو | Checks the opening seconds |
| [thumbnail-frames](docs/thumbnail-frames.md) | لقطات للصورة المصغرة | Picks thumbnail candidates |
| [publish-bundle](docs/publish-bundle.md) | تجميع ملفات النشر | Bundles publish files |
| [voiceover-mix](docs/voiceover-mix.md) | موسيقى تحت الصوت | Mixes music under voice |
| [clip-cutter](docs/clip-cutter.md) | قص مقاطع من فيديو طويل | Cuts clips from long video |
| [size-fit](docs/size-fit.md) | تصغير حجم الفيديو | Fits video under a size limit |
| [logo-overlay](docs/logo-overlay.md) | حط اللوغو على الفيديو | Adds a logo to video |
| [clip-join](docs/clip-join.md) | دمج المقدمة والفيديو والنهاية | Joins intro, video and outro |
| [srt-retime](docs/srt-retime.md) | تعديل توقيت الترجمة | Retimes subtitles |
| [srt-find](docs/srt-find.md) | إيجاد المقاطع من الترجمة | Finds clip moments in subtitles |
| [srt-slice](docs/srt-slice.md) | ترجمة لكل مقطع | Subtitles per clip |
| [scene-sheet](docs/scene-sheet.md) | صفحات لقطات مع التوقيت | Timestamped contact sheets |
| [speed-fit](docs/speed-fit.md) | تسريع خفيف ليفوت بالمدة | Fits video into a time limit |
| [region-blur](docs/region-blur.md) | تغطية معلومات بالفيديو | Covers areas in video |
| [photo-narration](docs/photo-narration.md) | فيديو من صور وصوت | Video from photos and voice |
| [bilingual-subs](docs/bilingual-subs.md) | ترجمة بلغتين | Two-language subtitles |
| [audio-denoise](docs/audio-denoise.md) | تخفيف ضجة الصوت | Reduces background noise |
| [chapter-maker](docs/chapter-maker.md) | فصول الفيديو | Makes video chapters |
| [title-card](docs/title-card.md) | بطاقة عنوان | Makes a title card |
| [exposure-check](docs/exposure-check.md) | فحص إضاءة الفيديو | Flags dark or washed-out video |
| [audio-offset](docs/audio-offset.md) | تزبيط توقيت الصوت مع الصورة | Fixes audio sync offset |
| [thumbnail-text](docs/thumbnail-text.md) | عنوان على الصورة المصغرة | Adds a headline to a thumbnail |
| [srt-split](docs/srt-split.md) | تقسيم الترجمة الطويلة | Splits long subtitles |
| [stack-videos](docs/stack-videos.md) | فيديوهين فوق بعض | Stacks two videos |
| [mute-sections](docs/mute-sections.md) | إخفاء أجزاء من الصوت | Mutes or bleeps sound |
| [file-integrity](docs/file-integrity.md) | فحص سلامة الملف | Checks a file is not damaged |
| [render-diff](docs/render-diff.md) | مقارنة نسختين فيديو | Compares two renders |
| [metadata-strip](docs/metadata-strip.md) | مسح المعلومات المخفية | Removes hidden file tags |
| [srt-transcript](docs/srt-transcript.md) | نص من الترجمة | Transcript from subtitles |
| [media-inventory](docs/media-inventory.md) | لائحة ملفات الميديا | Lists media files |
| [multi-format](docs/multi-format.md) | نسخ لكل المنصات | Makes platform formats |
| [delivery-check](docs/delivery-check.md) | فحص تسليم الزبون | Checks a client delivery |
| [srt-repair](docs/srt-repair.md) | تصليح ملف الترجمة | Repairs subtitles |
| [image-web](docs/image-web.md) | تجهيز الصور للويب | Prepares photos for the web |
| [csv-diff](docs/csv-diff.md) | مقارنة لوائح CSV | Compares CSV exports |
| [duplicate-files](docs/duplicate-files.md) | إيجاد الملفات المكررة | Finds duplicate files |
| [secret-scan](docs/secret-scan.md) | فحص الأسرار بالمشروع | Finds secrets before sharing |
| [clean-zip](docs/clean-zip.md) | zip نضيف للتسليم | Makes a clean delivery zip |
| [batch-rename](docs/batch-rename.md) | إعادة تسمية الملفات | Renames files safely |
| [csv-merge](docs/csv-merge.md) | دمج ملفات CSV | Merges CSV exports |
| [number-gaps](docs/number-gaps.md) | أرقام الفواتير الناقصة | Finds gaps in numbering |
| [folder-compare](docs/folder-compare.md) | فحص النسخة الاحتياطية | Verifies a folder copy |
| [cut-sections](docs/cut-sections.md) | قص الأغلاط من الفيديو | Cuts mistakes out of video |
| [audiogram](docs/audiogram.md) | فيديو من تسجيل صوتي | Video from an audio clip |
| [loudness-report](docs/loudness-report.md) | فحص صوت مجلد كامل | Checks loudness of a folder |
| [srt-pair-check](docs/srt-pair-check.md) | مقارنة الترجمة مع الأصل | Checks a translation against the original subtitles |
| [one-sided-audio](docs/one-sided-audio.md) | إصلاح الصوت بأذن وحدة | Fixes sound in one ear only |
| [frame-rate-fix](docs/frame-rate-fix.md) | تثبيت معدل الفريمات | Fixes variable frame rate |
| [srt-glossary-check](docs/srt-glossary-check.md) | توحيد الأسماء والمصطلحات بالترجمة | Keeps names and terms spelled right in captions |
| [link-clean](docs/link-clean.md) | تنظيف الروابط من التتبع | Removes tracking from links |
| [gif-preview](docs/gif-preview.md) | معاينة GIF من فيديو | Short GIF preview from a video |
| [black-bars-crop](docs/black-bars-crop.md) | قص الأشرطة السودا | Crops black bars |
| [audio-fades](docs/audio-fades.md) | تلاشي ببداية ونهاية المقطع | Fades a clip in and out |
| [credits-block](docs/credits-block.md) | نص الحقوق والمصادر | Credits text from the asset list |
| [srt-script-match](docs/srt-script-match.md) | مطابقة الترجمة مع السكربت | Checks captions against the script |
| [speaking-pace](docs/speaking-pace.md) | فحص سرعة الكلام | Finds too fast or slow speech |
| [clip-specs-check](docs/clip-specs-check.md) | فحص توافق المقاطع قبل الدمج | Lists clips that differ before joining |
| [srt-join](docs/srt-join.md) | دمج ترجمة عدة مقاطع | Joins subtitles of joined clips |
| [srt-chapter-suggest](docs/srt-chapter-suggest.md) | اقتراح فصول من الترجمة | Suggests chapters from subtitle pauses |
| [progress-bar](docs/progress-bar.md) | شريط تقدم للفيديو | Burns in a progress bar |
| [srt-vtt-convert](docs/srt-vtt-convert.md) | تحويل الترجمة بين SRT وVTT | Converts SRT and VTT subtitles |
| [audio-extract](docs/audio-extract.md) | استخراج الصوت من الفيديو | Saves the sound of a video |
| [csv-import-check](docs/csv-import-check.md) | فحص CSV قبل الاستيراد | Checks a CSV before import |
| [content-calendar-check](docs/content-calendar-check.md) | فحص جدول النشر | Checks a publishing calendar |
| [overdue-invoices](docs/overdue-invoices.md) | الفواتير المتأخرة | Lists overdue invoices |
| [timesheet-total](docs/timesheet-total.md) | جمع ساعات الشغل | Totals timesheet hours |
| [lower-third](docs/lower-third.md) | شريط اسم المتكلم | Name banner on a video |
| [photo-watermark](docs/photo-watermark.md) | لوغو على مجلد صور | Watermarks a folder of photos |
| [changelog-draft](docs/changelog-draft.md) | مسودة ملاحظات الإصدار | Drafts release notes from commits |
| [email-suppression](docs/email-suppression.md) | شيل ملغي الاشتراك من القائمة | Removes unsubscribed addresses |
| [expense-summary](docs/expense-summary.md) | ملخص المصاريف | Summarises expenses |
| [todo-scan](docs/todo-scan.md) | ملاحظات TODO قبل التسليم | Lists leftover TODO notes |
| [filler-finder](docs/filler-finder.md) | كشف كلمات الحشو | Finds filler words in captions |
| [html-link-check](docs/html-link-check.md) | روابط الموقع المكسورة | Finds broken links in a static site |
| [loudness-batch](docs/loudness-batch.md) | توحيد علو الصوت لمجلد | Levels the loudness of a folder |
| [calendar-to-ics](docs/calendar-to-ics.md) | من جدول لملف تقويم | Turns a CSV into a calendar file |
| [csv-to-vcard](docs/csv-to-vcard.md) | من CSV لجهات اتصال | Turns a CSV into phone contacts |
| [version-check](docs/version-check.md) | تطابق رقم الإصدار | Checks version numbers agree |
| [price-update](docs/price-update.md) | تعديل أسعار المنتجات | Updates product prices by a percentage |
| [ics-to-csv](docs/ics-to-csv.md) | من تقويم لجدول ساعات | Turns a calendar export into a table |
| [stock-reorder](docs/stock-reorder.md) | منتجات لازم تنطلب | Lists products to reorder |
| [i18n-check](docs/i18n-check.md) | فحص ملفات الترجمة للتطبيق | Checks app translation files |
| [csv-split](docs/csv-split.md) | تقسيم CSV كبير | Splits a large CSV |
| [photo-contact-sheet](docs/photo-contact-sheet.md) | لوحة صور مرقمة للاختيار | Numbered photo overview sheet |
| [audio-join](docs/audio-join.md) | دمج مقاطع صوت بحلقة | Joins audio parts into an episode |
| [podcast-feed-check](docs/podcast-feed-check.md) | فحص ملف RSS للبودكاست | Checks a podcast feed file |
| [csv-anonymize](docs/csv-anonymize.md) | إخفاء البيانات الشخصية من CSV | Masks personal columns |
| [folder-size-report](docs/folder-size-report.md) | شو آكل مساحة بالمجلد | Shows what takes up space |
| [git-big-files](docs/git-big-files.md) | ملفات كبيرة بتاريخ git | Finds large files in git history |
| [md-toc](docs/md-toc.md) | فهرس محتويات لملف Markdown | Table of contents for Markdown |
| [csv-column-map](docs/csv-column-map.md) | تغيير أسماء وترتيب أعمدة CSV | Renames and reorders CSV columns |
| [env-example-make](docs/env-example-make.md) | ملف .env.example بلا قيم | Makes a safe .env.example |
| [frame-grab](docs/frame-grab.md) | صور ثابتة من الفيديو | Saves stills from a video |
| [csv-date-fix](docs/csv-date-fix.md) | توحيد صيغ التواريخ | Unifies date formats in a CSV |
| [phone-format](docs/phone-format.md) | توحيد أرقام الهواتف | Puts phone numbers in one form |
| [license-header-check](docs/license-header-check.md) | ملفات ناقصها سطر الرخصة | Finds files missing a licence line |
| [zip-inspect](docs/zip-inspect.md) | فحص ملف zip قبل فكه | Checks a zip before extracting |
| [csv-profile](docs/csv-profile.md) | ملخص أعمدة CSV | Summarises CSV columns |
| [csv-to-markdown](docs/csv-to-markdown.md) | من CSV لجدول Markdown | Turns a CSV into a Markdown table |
| [list-compare](docs/list-compare.md) | مقارنة لائحتين | Compares two lists |
| [json-to-csv](docs/json-to-csv.md) | من JSON لـ CSV | Turns JSON records into a CSV |
| [readme-check](docs/readme-check.md) | فحص ملف README | Checks a README before publishing |
| [booking-clash-check](docs/booking-clash-check.md) | كشف الحجز المزدوج | Finds double bookings |
| [utm-build](docs/utm-build.md) | إضافة تتبع للحملات على الروابط | Adds campaign tags to links |
| [svg-safety-check](docs/svg-safety-check.md) | فحص أمان ملفات SVG | Checks SVG files before use |
| [git-tracked-check](docs/git-tracked-check.md) | ملفات ما لازم تكون على git | Finds files that should not be in git |
| [vcard-to-csv](docs/vcard-to-csv.md) | من جهات الاتصال لـ CSV | Turns vCard contacts into a CSV |
| [git-work-summary](docs/git-work-summary.md) | ملخص شغل git للزبون | Summarises git work for a period |
| [csv-group-total](docs/csv-group-total.md) | مجموع حسب المنتج أو الزبون | Totals a column per group |
| [iban-check](docs/iban-check.md) | فحص أرقام IBAN | Checks IBANs before payment |
| [free-slot-finder](docs/free-slot-finder.md) | إيجاد وقت فاضي للكل | Finds common free time |
| [docx-send-check](docs/docx-send-check.md) | فحص ملف Word قبل الإرسال | Checks a Word file before sending |
| [xlsx-send-check](docs/xlsx-send-check.md) | فحص ملف Excel قبل المشاركة | Checks a spreadsheet before sharing |
| [pptx-send-check](docs/pptx-send-check.md) | فحص العرض قبل الإرسال | Checks a deck before sending |
| [sitemap-check](docs/sitemap-check.md) | فحص خريطة الموقع | Checks a sitemap |
| [working-days](docs/working-days.md) | حساب أيام العمل | Counts working days |
| [margin-check](docs/margin-check.md) | فحص هامش الربح | Checks price margins |
| [epub-check](docs/epub-check.md) | فحص بنية الكتاب الإلكتروني | Checks an EPUB |
| [mailmerge-fill](docs/mailmerge-fill.md) | مسودات من قالب | Drafts from a template |
| [pin-check](docs/pin-check.md) | فحص تثبيت النسخ | Checks pinned versions |
| [mojibake-fix](docs/mojibake-fix.md) | تصليح النص المخربط | Repairs garbled text |
| [rtl-html-check](docs/rtl-html-check.md) | فحص اتجاه الصفحة العربية | Checks right-to-left pages |
| [renewal-reminder](docs/renewal-reminder.md) | تذكير بالتجديدات | Upcoming renewals |
| [hidden-char-check](docs/hidden-char-check.md) | كشف الأحرف المخفية | Finds hidden characters |
| [quote-build](docs/quote-build.md) | مسودة عرض سعر | Drafts a price quote |
| [cron-next](docs/cron-next.md) | مواعيد cron الجاية | Next cron runs |

## Rights / الحقوق
[Third-party notices](THIRD_PARTY_NOTICES.md). No open-source licence is granted for this repository's own content.
