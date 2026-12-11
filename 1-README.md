# UDA · Universal Data Analysis V202

**برنامج ويندوز بيقرا ملف إكسل أو CSV، ويطلع تقرير إدارة بالعربي.**

الإصدار 202.0.0 · 11 ديسمبر 2026 · أحمد بيومي (أدوات مصر)
صفحة المنتج: https://bayomi924-del.github.io/UDA-landing/

> الريبو ده فيه وثائق البرنامج ولقطاته، ومفيهوش ملف تنزيل.
> النسخة الكاملة بتتسلم بعد الشراء من صفحة المنتج، لأن ترخيص البرنامج بيمنع توزيعه أو مشاركته.

---

## إيه اللي بيعمله

- يقرا ملفات Excel (`xlsx` و `xls`) وملفات CSV.
- يفحص جودة البيانات قبل ما تعتمد على أي رقم: القيم الناقصة، والقيم غير الصالحة، والتكرارات.
- يطلع تقرير Excel كامل بالعربي: ملخص تنفيذي، الأرقام الرئيسية، التحليل، والقرارات المقترحة.
- يطلع تقرير PDF بالعربي، جاهز تبعتُه للعميل أو للإدارة.
- يطلع مشروع Power BI بملف PBIP فيه البيانات والمقاسات، بيفتح في Power BI Desktop بعد تفعيل معاينة PBIP.

## لمين

للمحاسب أو مدير المكتب اللي عنده ملف مبيعات أو مصروفات، ومطلوب منه تقرير شهري، وبيمله بإيده في أيام. البرنامج بيوصل لنفس التقرير بالعربي في دقايق.

## المتطلبات

- Windows 10 أو 11 (64-بت).
- 4 جيجا رام كافية: أعلى استهلاك اتقاس 852 ميجا على ملف 10 آلاف صف و30 عمود.
- مفيش تثبيت: تفك الضغط وتشغّل `UDA.exe`.
- مش محتاج إنترنت، ومش محتاج Office عشان يطلع التقرير.
- Excel 2010 أو أحدث لو هتفتح مخرجات الإكسل.

## اللي جوه النسخة الكاملة

- البرنامج كامل: `UDA.exe` مع ملفاته.
- دليل المستخدم بالعربي، 13 قسم، مكتوب لغير المتخصص. نسخة منه في الريبو: [USER-GUIDE-AR.pdf](USER-GUIDE-AR.pdf)
- الترخيص بالعربي والإنجليزي: [LICENCE.pdf](LICENCE.pdf)
- دليل البدء السريع: [QUICK-START.pdf](QUICK-START.pdf)
- ملاحظات الإصدار: [RELEASE-NOTES-AR.md](RELEASE-NOTES-AR.md)

## الحدود الحالية، اقرأها قبل ما تشتري

النسخة الحالية: تقرير Excel وPDF بالعربي شغالين. الوورد ولوحة المؤشرات لسه بيتظبطوا (فيهم نصوص إنجليزي)، وشيت البحث بيطلع خطأ في 14 حالة من 132، ومفيش ملف `.pbix`، مشروع Power BI بيطلع بالبيانات والمقاسات وبيحتاج تفعيل معاينة PBIP. التحديثات مجانية لكل من يشتري.

## السعر

25 دولارًا أمريكيًا، دفعة واحدة، لجهاز ويندوز واحد، والتحديثات مجانية لكل من يشتري النسخة دي. السعر في صفحة المنتج هو نفسه في كل القنوات.

## الترخيص

استخدام على جهاز ويندوز واحد، من غير حد زمني، لشغلك أو شغل شركتك. مسموح تستخدم التقارير اللي بيطلعها مع عملائك، وتنقل البرنامج لجهاز جديد لو غيّرت جهازك بشرط تشيله من القديم. ممنوع تبيع البرنامج أو توزّعه أو تشاركه أو تأجره. النص الكامل في [LICENCE.pdf](LICENCE.pdf).

## لقطات من البرنامج

نافذة البرنامج بعد فتح ملف وكتابة الطلب:

![نافذة برنامج UDA](uda-window.png)

لوحة المؤشرات كما تخرج من البرنامج على ملف مبيعات فيه 600 صف و6 أعمدة:

![لوحة المؤشرات بالعربي](uda-dashboard-ar.png)

ملخص النتائج والتوصيات في التقرير:

![ملخص النتائج والتوصيات](uda-findings-ar.png)

الصور من البرنامج نفسه على ملف تجريبي، وليست بيانات عميل.

---

# UDA · Universal Data Analysis V202 (English)

**A Windows program that reads an Excel or CSV file and produces an Arabic management report.**

Version 202.0.0 · 11 December 2026 · Ahmed Bayomi (Adawat Masr)
Product page: https://bayomi924-del.github.io/UDA-landing/

> This repository holds the program's documentation and screenshots. There is no download here.
> The full build is delivered after purchase from the product page, because the licence does not allow redistributing or sharing the program.

## What it does

- Reads Excel files (`xlsx` and `xls`) and CSV files.
- Checks data quality before you trust any number: missing values, invalid values, duplicates.
- Produces a full Excel report in Arabic: executive summary, key figures, analysis, and recommended decisions.
- Produces an Arabic PDF report you can send to a client or to management.
- Produces a Power BI project (PBIP file) with the data and measures; it opens in Power BI Desktop with the PBIP preview feature enabled.

## Who it is for

Accountants and office managers with a sales or expenses file and a monthly report to produce by hand. The program reaches the same Arabic report in minutes.

## What you need

- Windows 10 or 11, 64-bit.
- 4 GB of RAM is enough: peak measured was 852 MB on a 10,000-row, 30-column file.
- No installation: unzip and run `UDA.exe`.
- No internet and no Office needed to produce the reports.
- Excel 2010 or later if you want to open the Excel outputs.

## In the paid package

- The program (`UDA.exe` and its files).
- The Arabic user guide, 13 sections, written for non-specialists: [USER-GUIDE-AR.pdf](USER-GUIDE-AR.pdf)
- The licence in Arabic and English: [LICENCE.pdf](LICENCE.pdf)
- The quick-start guide: [QUICK-START.pdf](QUICK-START.pdf)
- The release notes (Arabic): [RELEASE-NOTES-AR.md](RELEASE-NOTES-AR.md)

## Current limitations, read before buying

The current version produces the Arabic Excel and PDF reports in full. The Word report and the dashboard are still being fixed and contain English text; the search sheet returns an error in 14 of 132 cases; there is no `.pbix` file, and the Power BI project needs the PBIP preview enabled. Updates are free for everyone who buys this version.

## Price

25 US dollars, one-time, for one Windows computer, with free updates for everyone who buys this version. The price is the same on every channel.

## Licence

One Windows computer, no time limit, for your own work or your company's. You may use the reports it produces with your own clients and move the program to a new computer if you change machines, as long as you remove it from the old one. You may not sell, distribute, share or rent the program. Full text in [LICENCE.pdf](LICENCE.pdf).

## Screenshots

The program window after loading a file and typing the request:

![UDA program window](uda-window.png)

The dashboard the program produces on a 600-row, 6-column sales file:

![Arabic dashboard](uda-dashboard-ar.png)

The findings and recommendations summary in the report:

![Findings and recommendations](uda-findings-ar.png)

The screenshots come from the program itself on a sample file, not client data.

---

## Contact / التواصل

افتح Issue في الريبو، أو استخدم بيانات التواصل الموجودة على [صفحة المنتج](https://bayomi924-del.github.io/UDA-landing/).
Open an issue in this repository, or use the contact details on the [product page](https://bayomi924-del.github.io/UDA-landing/).
