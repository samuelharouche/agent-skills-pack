# overdue-followup

**عربي:** من ملف الفواتير (CSV أو Excel) لمسودة تذكير وحدة لكل زبون متأخر بالدفع، وأي زبون سجله مش واضح بيتوقف لحد ما تشوفه. ما بيبعت شي.

**English:** From a CSV or Excel invoice export to one reminder draft per late client. A client with unclear records is held back for you to check. Nothing is sent.

بيقرأ تصدير Xero و QuickBooks و Zoho Invoice (بأسماء الأعمدة الإنكليزية) وبيطالب بس بالرصيد الباقي.

Reads Xero, QuickBooks and Zoho Invoice exports with English column names, and chases only the balance still owed.

## شو ما بيعمل / What it will not do

ما بيبعت شي. الزبون يلي عندو إشعار دائن أو رقم فاتورة مكرر أو خانة دفع مش واضحة ما بتنعمل إلو مسودة. وما بيعرف عن دفعة مش موجودة بالملف، فتأكد من البنك قبل ما تبعت.

Sends nothing. A client with a credit note, a repeated invoice number or an unclear paid cell gets no draft. It knows nothing about payments missing from the export, so check the bank before sending.

**التجربة:** اختبارات آلية وتجربة وحدة على بيانات مصنوعة. لسا ما انجرّب على ملف حقيقي من زبون.

**Tested:** automated tests and one trial run on made-up data. Not yet tried on a real customer's file.

Skills used / السكيلز المستخدمة: [overdue-invoices](overdue-invoices.md), [mailmerge-fill](mailmerge-fill.md)
