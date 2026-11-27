# Projects | المشاريع

**Projects** · [Hesabati](#hesabati) · [SCSN Studio](#scsn-studio) · [Mobix](#mobix)

**العربية** · [حساباتي](#حساباتي) · [استوديو SCSN](#استوديو-scsn) · [موبيكس](#موبيكس)

## Hesabati

Hesabati is an Android app for shops that handle currency exchange, remittances, and customer debts. I built the app with Flutter and Dart and implemented the ledger and account access in Supabase and PostgreSQL.

- **Cash register:** tracks each currency separately, shows a USD valuation at the rates entered by the operator, and calculates closing balances from recorded transactions. Movements after closing carry over to the next opening.
- **Remittances:** records cash and Sham Cash settlements. When the customer pays in a different currency, the app calculates the settlement amount and posts it to the applicable balance.
- **Customers and reporting:** tracks loans and repayments and lets operators review individual transactions by period and type.
- **Localization:** Arabic with right-to-left layout, English, and Turkish.

## حساباتي

تطبيق أندرويد لمحلات الصرافة والحوالات ومتابعة ديون العملاء. طوّرت الواجهات باستخدام Flutter وDart، ونفّذت منطق دفتر الحركات وصلاحيات الحسابات باستخدام Supabase وPostgreSQL.

- **الصندوق** يتابع رصيد كل عملة ويعرض قيمتها بالدولار وفق أسعار التقييم المدخلة. يحسب الإقفال من الحركات المسجّلة، ويرحّل الحركات اللاحقة إلى الافتتاح التالي.
- **الحوالات** يسجّل التسوية نقدًا أو عبر شام كاش. إذا دفع العميل بعملة مختلفة، يحسب التطبيق مبلغ التسوية ويسجّله على رصيد العملة المستخدمة.
- **العملاء والتقارير** يتابع الديون والتحصيل ويتيح مراجعة العمليات بحسب الفترة والنوع.
- **اللغات** العربية باتجاه من اليمين إلى اليسار، والإنجليزية، والتركية.

## Screenshots | صور التطبيق

Cash register and remittance history with sample data.

الصندوق وسجل الحوالات ببيانات تجريبية.

<p>
  <img src="hesabati/cash-register.png" width="310" alt="Hesabati cash register showing currency balances">
  <img src="hesabati/remittances.png" width="310" alt="Hesabati remittance history showing incoming and outgoing transactions">
</p>

---

## SCSN Studio

A native Windows application for editing scanned documents, acquiring pages from physical scanners, and sending edited pages to other applications through a virtual TWAIN scanner.

- **Document editing:** import images or PDF files, crop and resize pages, rotate or reorder them, and export the result as a multipage PDF.
- **Scanner integration:** acquire pages from USB or Wi-Fi scanners through Windows Image Acquisition (WIA), then make the edited pages available to compatible TWAIN applications.
- **Implementation:** native C++20 for Windows 10 and 11, with x86 and x64 builds.

## استوديو SCSN

تطبيق Windows أصلي لتحرير المستندات ومسحها ضوئيًا وإرسال الصفحات المحرّرة إلى برامج أخرى عبر ماسح TWAIN افتراضي.

- **تحرير المستندات** يستورد الصور وملفات PDF ويتيح قص الصفحات وتحجيمها وتدويرها وترتيبها، ثم تصديرها إلى PDF متعدد الصفحات.
- **تكامل الماسحات** يدعم أجهزة USB وWi-Fi عبر واجهة WIA في Windows، ويتيح إرسال الصفحات إلى البرامج المتوافقة مع TWAIN.
- **التقنيات** C++20 على Windows 10 و11، مع إصدارات x86 وx64.

### SCSN Studio screenshots | صور استوديو SCSN

Document editor with a synthetic sample and scanner selection with sample device names.

محرّر المستندات بصفحة تجريبية، ونافذة اختيار الماسح بأسماء أجهزة تجريبية.

![SCSN Studio document editor](scsn-studio/document-editor.png)

![SCSN Studio scanner selection](scsn-studio/scanner-picker.png)

---

## Mobix

A Windows desktop app for mobile phone shops and repair businesses. It brings inventory, sales, purchases and expenses, device intake, repairs, customer balances, and reports into one workspace.

- **Inventory** supports barcode lookup, stock adjustments, categories, and multilingual product names.
- **Shop workflows** include device intake, repairs, customer balances, and configurable receipts.
- **Implementation** uses C#, .NET 10, WPF, EF Core, and MySQL. The interface supports Arabic, English, and Turkish.

## موبيكس

تطبيق Windows لإدارة محلات الموبايل والصيانة. يجمع المخزون والمبيعات والمشتريات والمصروفات، واستلام الأجهزة والصيانة، وذمم العملاء والتقارير.

- يدعم المخزون البحث بالباركود والتصنيفات وتعديل الكميات وأسماء الأصناف بلغات متعددة.
- يستخدم C# و.NET 10 وWPF وEF Core وMySQL، مع واجهة بالعربية والإنجليزية والتركية.

### Mobix screenshots | صور موبيكس

Dashboard and inventory editor with a sample product.

![Mobix dashboard with Arabic navigation](mobix/dashboard.png)

![Mobix inventory editor with a sample product](mobix/inventory-editor.png)
