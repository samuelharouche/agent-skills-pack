# mailing-list-prep

**عربي:** من ملف جهات الاتصال (CSV أو Excel) للائحة إرسال جاهزة: بيشيل اللي ألغوا الاشتراك، وبيعرض العناوين الغلط والمكررة، وبيوحّد أرقام التلفون. ما بيبعت شي.

**English:** From a CSV or Excel contacts export to a send-ready list: unsubscribed addresses removed, bad and repeated ones listed, phone numbers in one form. Nothing is sent.

بيقبل أكتر من ملف إلغاء اشتراك أو عناوين مرتدّة، مهما كان اسم العمود.

Accepts several unsubscribe or bounce files, whatever their column is called.

ملف Google Contacts أو Outlook بيمشي متل ما هو، ومين لغى الاشتراك بأي عنوان من عناوينه بينشال.

A Google Contacts or Outlook export works as it is, and unsubscribing any one of a person's addresses leaves them out.

العنوان الفاضي أو المكسور ما بيدخل لائحة الإرسال، وبينحفظ بملف لحاله لتصلّحه.

Empty or broken addresses are kept out of the send list and saved in a separate file to fix.

## شو ما بيعمل / What it will not do

ما بيبعت شي وما بيصلّح عنوان من عندو، والعناوين يلي فيها غلط إملائي بالدومين بيعرضها بس. وما بيعرف إذا الشخص وافق يوصلو منك.

Sends nothing and corrects no address on its own; mistyped mail domains are only listed. It cannot tell whether a person agreed to hear from you.

**التجربة:** اختبارات آلية وتجربة وحدة على بيانات مصنوعة. لسا ما انجرّب على ملف حقيقي من زبون.

**Tested:** automated tests and one trial run on made-up data. Not yet tried on a real customer's file.

Skills used / السكيلز المستخدمة: [csv-import-check](csv-import-check.md), [phone-format](phone-format.md), [email-suppression](email-suppression.md), [contact-dedupe](contact-dedupe.md), [csv-formula-guard](csv-formula-guard.md)
