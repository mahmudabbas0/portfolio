# Projects | المشاريع

[English](#hesabati) · [العربية](#حساباتي)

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
