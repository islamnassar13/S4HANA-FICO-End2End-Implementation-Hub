> [!NOTE]
> **Source Attribution:** Based on original material by [SAP SE](https://www.sap.com/) — the SAP S/4HANA Fully-Activated Appliance Getting Started Guide, SAP Cloud Appliance Library documentation and trial FAQ, SAP Learning course content, SAP Community posts and SAP product pages — restructured, cross-checked and turned into a cost-first execution plan by **Islam Nassar** for personal reference and advanced consultancy purposes. All facts verified on **31 December 2026**; SAP changes trial terms without notice, so re-open the links before you commit money or time.

# بيئة SAP للتدريب على FICO — من الصفر ومن غير فلوس

**آخر مراجعة:** 31 ديسمبر 2026 · **الهدف:** S/4HANA شغّالة، بصلاحية **SPRO** (customizing حقيقي مش عرض)، على لابتوب ويندوز، والتكلفة من جيبك = **صفر**.

---

## الخلاصة في 30 ثانية

- **مفيش طريقة مجانية 100% ومضمونة تديك S/4HANA بـSPRO.** دي الخلاصة الصادقة بعد البحث كله: كل مسار فيه customizing حقيقي وراه فلوس، سواء استضافة أو اشتراك.
- **المجاني تماماً وبلا كارت:** **SAP Learning Hub Student Edition** — بإيميل الجامعة بتاخد 12 شهر فيه كل الكتالوج + **بيئات تدريب** + محاولتين شهادة، وبيتجدد مجاناً طول ما إنت مقيد.
- **الـtrial التاني** (S/4HANA Cloud Public Edition، مجاني 100%) **مفيهوش SPRO** ولا customizing ولا رفع بيانات. بيتفعّل في دقيقة، لكنه عرض للتعرف مش بيئة تدريب.
- **مفيش ECC مجاني قانوني يتنزّل على اللابتوب.** الـECC الوحيد المجاني هو قالب **IDES EHP8** في CAL (نفس فكرة الـ30 يوم)، وفيه بلاغات إن تفعيله بيفشل من أكتوبر 2026.
- **لو عايز SPRO مضمون:** المسار الوحيد هو **CAL Fully-Activated Appliance**، بس ده **مش مجاني 100%** — محتاج كارت للتحقق، والاستضافة ~**€3/ساعة**، ولو الكريدت خلص بتدفع من جيبك. عشان كده بقى **خيار تاني** مش أول، ومحتاج موافقتك.
- **نسخة الـABAP Developer Edition (Docker) اتشالت نهائي** في 17 نوفمبر 2026، ومكانش فيها FICO أصلاً.
- **أي "SAP VM" أو "IDES download" من موقع مش SAP** = مخالفة حقوق + غالباً مالوير. متعملهاش.

---

## إسلام عايز إيه بالظبط (المعايير اللي رتّبت عليها)

| المعيار | التفصيل |
|---|---|
| النظام | **S/4HANA** أولاً؛ لو مش متاح مجاناً يبقى **ECC 6.0** |
| الصلاحية | **SPRO / customizing** — بيئة عرض مش مقبولة |
| الواجهة | SAP GUI أو Fiori — مش فارقة |
| الجهاز | لابتوب ويندوز (10/11) |
| الفلوس | **صفر** — مفيش أدوات مدفوعة |

المعيار اللي بيحكم كل حاجة: **SPRO**. أي بيئة مفيهاش customizing بتخرج من المنافسة مهما كانت سهلة.

---

## جدول المقارنة السريع

| المسار | بيديك إيه | 100% مجاني؟ | SPRO؟ | الصعوبة |
|---|---|---|---|---|
| **Student Edition** (بإيميل الجامعة) | كل الكتالوج + بيئات تدريب + محاولتين شهادة، 12 شهر | ✅ آه، بلا كارت | غير مضمون | سهلة |
| **S/4HANA Cloud Public trial** | S/4HANA حقيقية، ديمو مشترك، Finance scenarios | ✅ آه، بلا كارت | ❌ | سهلة جداً |
| **SAP UCC / University Alliances** | نظام S/4HANA تدريسي بـcustomizing كامل | ✅ (عن طريق جامعتك) | ✅ | متوسطة (محتاج دكتور) |
| **CAL — S/4HANA 2025 FAA (trial)** | S/4HANA كاملة + admin + SPRO | ❌ استضافة ~€3/س | ✅ | متوسطة |
| **CAL — IDES EHP8 (ECC 6.0)** | ECC كامل + SPRO | ❌ نفس الاستضافة | ✅ | متوسطة |
| SAP BTP ABAP trial | ABAP Platform بس | ✅ | ❌ (مفيش FICO) | متوسطة |
| IDES مستضاف من طرف تالت | ECC/S4 + SPRO | ❌ $15–$119/شهر | ✅ | سهلة |
| ECC على VM محلي | ECC | ❌ غير قانوني مجاناً | — | عالية جداً |

![مسار اختيار البيئة](sap-practice-environment-decision.png)

*الرسم: مسار القرار من الهدف لأقرب بيئة مجانية. الأخضر = المسار الموصى به، الرمادي = مفيد بس مش كفاية، الأحمر = مسدود.*

---

## المسارات بالتفصيل

### 1) SAP GUI for Windows — الـclient نفسه

**بيديك إيه:** البرنامج اللي بتفتح بيه أي نظام ABAP (ECC أو S/4HANA) بشكل كلاسيكي. ده مش بيئة، ده واجهة.

**مجاني؟** آه. فيه مسارين رسميين:

- **من غير S-user:** صفحة **SAP Developer Trials and Downloads** فيها قسم **SAP GUI Family**، وفيه **SAP GUI for Windows 8.10** (تاريخ الإصدار 16 يناير 2026، حجم 549.4 MB) و**SAP GUI for Java 8.10** (2.58 GB). التحميل مجاني.
- **بـS-user:** من **SAP for Me → Software Downloads**، وده محتاج صلاحية *Software Download* من أدمن الشركة.

**المتطلبات:** ويندوز 10/11 (64-bit)، حوالي 1 جيجا مساحة، وشبكة توصل للـsystem. **من غير system الـGUI مش بيعمل حاجة.**

**ملاحظات:** مفيش SAP GUI للـiPad/iPhone/Android — على الموبايل بتشتغل من المتصفح (WebGUI أو Fiori).

**الحكم:** إلزامي لو هتشتغل GUI على FAA أو ECC. حمّله من SAP بس، مش من مواقع تانية.

---

### 2) SAP NetWeaver AS ABAP Developer Edition / ABAP Cloud Developer Trial (Docker)

**كانت إيه:** صورة Docker فيها **ABAP Platform** (مش ERP) — بتديك ABAP workbench وFiori launchpad وADT، **ومفيهاش FI/CO ولا أي application component**. يعني حتى وهي كانت شغالة، مكانتش هتفيد في FICO.

**الوضع الحالي (مهم):**

- نسخ **AS ABAP 7.5x Developer Edition** (اللي كانت على ASE) **اتسحبت** — SAP أعلنت سحبها من الموقع ومن CAL في **30 سبتمبر 2026**.
- **ABAP Cloud Developer Trial** (2023 ثم 2025 على Docker) **اتوقف نهائياً من 17 نوفمبر 2026** — "no longer available in any version, either on Dockerhub or SAP Cloud Appliance Library".

**المتطلبات لما كانت شغالة:** Docker Desktop على ويندوز (WSL2)، وذاكرة ومساحة معقولة. الترخيص كان بيخلص كل 3 شهور وتجيبه من minisap.

**الحكم:** **مش خيار** — مش متاحة، ومكانش فيها FICO من الأساس. أي حد بيقولك "نزّل الـABAP trial واتدرب على FICO" كلامه قديم بسنتين.

---

### 3) SAP S/4HANA Fully-Activated Appliance + SAP Cloud Appliance Library (المسار المضمون لSPRO)

ده **المسار الوحيد اللي بيضمن SPRO**، بس **مش مجاني 100%** — عشان كده ترتيبه رقم 4 في التوصية النهائية.

**بيديك إيه بالظبط:**

- **SAP S/4HANA 2025** (SP00 / FPS01 / FPS02 موجودين كقوالب) على **SAP HANA 2.0** + ABAP Platform + Fiori/Gateway + SAP Best Practices 2025.
- **4 clients:** `000` (delivery)، `100` (ديمو كامل بشركة 1710 أمريكية وبيانات)، `200` (تفعيل Best Practices بنفسك)، `400` (Best Practices مفعّلة لكل الـ43 localization).
- **كل صلاحيات الـadmin:** DDIC وSAP* بالـmaster password اللي بتحدده وقت الإنشاء، وSPRO بيفتح عادي. **دي النقطة اللي بتفرق عن كل trial تاني.**
- **محتوى FICO جاهز:** الـBest Practices 2025 فيها **189 process** تحت Finance، وفيه demo guides رسمية لـ: Accounting & Financial Close، General Ledger Allocation Cycle، Universal Allocation for Finance & Controlling، Investments/Asset Accounting، Credit Management، Bank Account Management، Group Reporting، Lease-In Accounting، Financial Planning & Analysis.

**بتشتغل على إيه:** مش على اللابتوب. بتتنشر على **AWS أو Microsoft Azure أو Google Cloud** من CAL، وبتاخد حوالي **2–3 ساعات** لحد ما تبقى جاهزة. عدد الـVMs: **2 أساسيين** (ABAP/HANA + NetWeaver Java/ADS) و**RDP اختياري** (ويندوز فيه SAP GUI متثبت — أسهل طريقة للدخول). الـBI Platform مش جزء من القالب من 2025.

**مجانية ولا لأ؟** هنا التفصيل اللي بيلخبط الناس:

| البند | التكلفة |
|---|---|
| ترخيص SAP S/4HANA (أول 30 يوم) | **0** — 30-Day Trial License Agreement |
| اشتراك SAP Cloud Appliance Library (أول 30 يوم) | **0** |
| استضافة السحابة (AWS/Azure/GCP) | **عليك** — SAP نفسها بتقدّرها ~**3 يورو/ساعة** |
| بعد 30 يوم | النظام بيتوقف (Suspended) وتحتاج ترخيص + اشتراك CAL |

رقم مرجعي تاني من AWS: نشر الـFAA على `r6i.8xlarge` (32 vCPU / 256 GB) بيطلع حوالي **$1,471.68/شهر** كومبيوت + ~$175 تخزين = **~$1,647/شهر** لو سايبه شغال 24/7.

**يعني بالحساب العملي:** 3 يورو/ساعة × 30 ساعة في الأسبوع ≈ **€360/شهر** لو سايبه شغال على طول؛ ولو بتفتحه وقت المذاكرة بس (2–3 ساعات/يوم) ≈ **€180–270**. وكريدت **Google Cloud** المجاني ($300 / 90 يوم) بيغطي **~85–100 ساعة** — كفاية لشهر تدريب مكثّف لو نظّمت وقتك.

**قواعد الـtrial (مهمة):** ممنوع استخدامه في تطوير/PoC لغرض تجاري، أو استضافة كورس/ورشة لموظفين أو عملاء، أو عرض على عملاء محتملين، أو benchmarking. **التدريب الشخصي والـsandboxing مسموح** — وده بالظبط حالتك.

**SPRO؟** ✅ آه، وده الفرق الجوهري عن أي trial تاني.

---

### 4) SAP BTP ABAP trial و SAP Business One demo وباقي الـsandboxes المجانية

| الخيار | بيديك إيه | SPRO/FICO؟ | الحكم |
|---|---|---|---|
| **SAP BTP trial — ABAP environment** | ABAP Platform على السحابة، **90 يوم** كحد أقصى (30 + تمديد)، instance مشتركة بين كل مستخدمي الـtrial | ❌ مفيش FI/CO | للتطوير بـABAP بس |
| **SAP BTP free tier** | نفس الحاجة بس **بمحاسبة** (يحتاج اتفاقية تجارية BTPEA أو Pay-As-You-Go) | ❌ | مش مجاني فعلياً |
| **SAP Business One (trial)** | نسخة trial من غير ترخيص عن طريق شريك، لمدة ومستخدمين محدودين؛ فيها Financials (GL/AP/AR) | ❌ مش FICO ومش S/4 | مش مفيد لهدفك |
| **SAP HANA, express edition / HANA Cloud trial** | داتابيز بس | ❌ | مالوش علاقة |
| **SAP Build / AppGyver / Joule trials** | أدوات low-code وAI | ❌ | مالوش علاقة |

**الخلاصة:** مفيش sandbox مجاني تاني من SAP فيه FICO. اللي موجود إما ABAP أو داتابيز أو Business One.

---

### 5) SAP Learning Hub / SAP Learning / openSAP — التدريب الرسمي المجاني

| الخيار | المحتوى | بيئة عملية؟ | فلوس |
|---|---|---|---|
| **learning.sap.com** | كورسات وLearning Journeys لكل الموديولات، تقدر تقراها من غير تسجيل | ❌ | مجاني |
| **SAP Learning Hub, student edition** | كل الكتالوج + **بيئات تدريب** + محاولتي شهادة | ✅ | **مجاني** بإثبات قيد جامعي |
| **SAP Learning Hub (مدفوع)** | الكتالوج + **60 ساعة** على أنظمة حقيقية + 4 محاولات شهادة | ✅ | ~$1,600–$2,950/سنة |
| **openSAP (القديم)** | كورسات مفتوحة | ❌ | مجاني (اندمج في SAP Learning) |

**مسار FICO على learning.sap.com:** Learning Journey اسمها **Implementing Financial Accounting in SAP S/4HANA Cloud** — بتغطي GL وAP وAR وAsset Accounting وPeriod/Year-End Close والـReporting، ومبنية على مسار الشهادة. المحتوى مجاني بالكامل، واللي مدفوع هو **البيئة** والامتحان.

**Student Edition — إنت عندك إيميل جامعة، فالمسار ده مفتوح لك فعلاً.** اللي محتاجه بالظبط:

1. **حساب SAP Universal ID** على `learning.sap.com` (سجّل بالإيميل الجامعي نفسه، والاسم بحروف لاتينية).
2. **التحقق من صفة الطالب:** صفحة *Student edition* → *Let's verify your student status* → املأ الفورم. جهّز:
   - **الإيميل الجامعي** (اللي بيتحقق منه).
   - **بيانات دخول الجامعة** (اسم المستخدم/ID وكلمة السر) — بيطلبوها كإثبات.
   - صورة/إثبات قيد لو طلبوا.
3. **استنى إيميل التحقق:** خلال **يوم عمل**، والتفعيل الكامل (البيئات + محاولات الشهادة) ممكن ياخد لحد **72 ساعة**. تقدر تذاكر المحتوى فوراً وانت مستني.
4. بعد التفعيل: **Learning Journeys** تفتح بالكامل + **بيئات التدريب** + **محاولتين شهادة**.

**اللي بتاخده:** الكتالوج كامل، مسار *Implementing Financial Accounting in SAP S/4HANA Cloud* (GL/AP/AR/AA/Close/Reporting)، بيئات تدريب على أنظمة SAP، ومحاولتين امتحان شهادة.

**اللي مش مضمون:** بيئات الـStudent Edition معمولة لتمارين الكورسات، والصلاحيات فيها محدودة — **مش مضمون إن SPRO يفتح فيها بصلاحية كاملة**. جرّبها؛ لو SPRO فتح، تمام. لو لأ، البيئات دي للتعلم الموجّه، وSPRO الحقيقي في مسار CAL.

**الحكم:** أفضل مسار مجاني للتعلم والشهادة، ومش بديل عن مسار CAL لو عايز customizing كامل. استخدمهم مع بعض: الطالب للكورس والامتحان، والـCAL للـSPRO.

### خطوات تفعيل Student Edition بالتفصيل (المسار الأول)

1. **اتأكد من صفة القيد:** لازم تكون **مقيد فعلاً** في جامعة/معهد وقت التسجيل. التحقق بيتم عن طريق شريك اسمه **SheerID**، وبيطلب **بيانات دخول بوابة الجامعة** و**رقم الطالب (student ID)**.
2. **سجّل:** افتح `learning.sap.com/free-student-edition` → *Log in / Create account* → اعمل **SAP Universal ID** بالإيميل الجامعي، والاسم **بحروف لاتينية**.
3. **فورم التحقق:** املأ بياناتك واختار جامعتك. لو جامعتك مش في القائمة، اختار *Other* وارفع إثبات قيد (شهادة قيد/كارنيه).
4. **استنى:** إيميل التحقق خلال **يوم عمل**، والتفعيل الكامل لحد **72 ساعة**. تقدر تذاكر المحتوى وانت مستني.
5. **أول حاجة بعد التفعيل:** افتح Learning Journey اسمها **Implementing Financial Accounting in SAP S/4HANA Cloud** — دي بتغطي GL/AP/AR/AA/Close/Reporting وبتمهّد لشهادة.
6. **بيئات التدريب:** من داخل الكورس هتلاقي **SAP Learning System Access**. افتح نظام S/4HANA، وجرّب تدخل `SPRO`. لو فتح → تمام، عندك customizing. لو لأ → البيئة للتمارين الموجّهة بس، وSPRO هيحتاج مسار CAL.
7. **المدة:** **12 شهر**، وبيتجدد مجاناً طول ما إنت مقيد.
8. **لو التحقق فشل:** غالباً المشكلة في إن الإيميل مش تابع للجامعة أو إن الدولة مش مدعومة في SheerID (زي تونس مثلاً). كلّم مكتب العلاقات الدولية/شؤون الطلاب في جامعتك، أو جرّب التحقق بكارنيه الطالب.

**اللي بتاخده بالظبط:** كتالوج SAP Learning كامل + محاولتين امتحان شهادة (أي شهادة) + جلسات مباشرة مع خبراء + بيئات تدريب سحابية.

---

### 6) IDES مستضاف من طرف تالت (hosted IDES)

فيه شركات بتأجّر access على أنظمة ECC/S4 جاهزة (IDES) بالساعة أو بالشهر. الأسعار اللي رصدها مراجعة مستقلة في 2025–2026:

- من **$15–$47/شهر** للعروض الرخيصة (وفي شكاوى نصب على بعضها).
- **$59–$99/شهر** للعروض المتوسطة (Michael Management مثلاً شركة تدريب معروفة ومرخّصة).
- **~$119/شهر** لعروض فيها كل الموديولات ودعم developer key.

**المشكلة مش السعر بس:** SAP بتقول إن **IDES بيتوزّع من SAP على العملاء والشركاء فقط**، وبعض المزوّدين بيشتغلوا على "evaluation licenses" وده وضع قانوني ملتبس. يعني بتدفع، ولسه مش ضامن إن الوضع سليم.

**الحكم:** مرفوض — إنت قافل باب الدفع، وأصلاً عندك بديل مجاني أقوى (CAL).

---

### 7) ECC 6.0 IDES — الوضع القانوني والحقيقي

**إيه هو IDES؟** Internet Demonstration and Evaluation System: نظام SAP جاهز بشركة وهمية كاملة (بيانات ماستر + معاملات + customizing) — أحسن حاجة للتدريب على SPRO لأنه معمول أصلاً للـdemo والـtraining.

**قانوني؟**

- **مش بيتباع للأفراد.** الرد الرسمي على SAP Community من موظف SAP: *"IDES is for customers and partners only. The only valid legal place to get IDES is from SAP, all other places are violating copyright laws."* (المصدر قديم 2009، بس المبدأ ما اتغيرش: IDES مش منتج بيت باع.)
- **الطريق القانوني الوحيد المجاني:** قالب **IDES EHP8 FOR SAP ERP 6.0 on SAP ASE, June 2021** في **CAL**، وهو معلّم **TRIAL** — يعني 30 يوم بدون ترخيص، وتدفع استضافة بس (نفس منطق الـFAA).
- **تحذير حالي:** فيه بلاغ على SAP Community (أكتوبر 2026) إن تفعيل الـtrial للقالب ده بيرجع خطأ *"we are not able to provide the requested solution at this time"*، وإنه كان شغال قبل كده. يعني ممكن تلاقيه مقفول وقت ما تجرّب.

**عن النسخة اللي عندك:** النسخة اللي جبتها من صاحب مصدرها **غير معروف**، فمش هنبني عليها أي خطوة هنا — لا تثبيت ولا إعدادات ولا ترخيص. مش لأنها أكيد وحشة، لأن مفيش طريقة تتأكد إنها سليمة، وSAP مش هتساعدك فيها لو حصل مشكلة. سيبها على جنب واشتغل على بيئة CAL.

**اللي بيحصل لو نزّلته من موقع غير رسمي:** مخالفة حقوق SAP (النظام كله ملك SAP، والـIDES مش موزّع للعامة)، + الملفات دي أشهر ناقل مالوير في مجتمع SAP (سيرفرات فيها backdoors وأحياناً miner)، + مش هتلاقي دعم ولا تحديثات ولا notes. **متغلطش الغلطة دي على لابتوب فيه شغل.**

**مستقبل ECC:** الـmainstream maintenance لـSAP ERP 6.0 (EHP 6–8) **بينتهي 31 ديسمبر 2027**، وفيه extended maintenance بفلوس لحد **2030**. يعني الشركات لسه شغالة عليه، بس السوق بيتحرك لـS/4HANA. تتعلم ECC = تتعلم منطق الـFI/CO، لكن **متعملش ده على حساب S/4**.

---

## اللي الناس فعلاً بتعمله (كونتنت مجاني بالاسم)

الفيديوهات والبلوجات المجانية مش بتديك بيئة، لكنها بتديك **الشرح والتمرين الموجّه** اللي يخليك تستفيد من أي بيئة تلاقيها. دي الحاجات اللي بتتكرر في المجتمع:

**يوتيوب**
- **SAP EASY E LEARNING** — كورس *SAP FICO Complete Course 2026* مقسّم كلاسات: Class 1 مجاني للمبتدئين، و**Class 2 عن SAP Navigation وSPRO وS/4HANA** (48 دقيقة). أقرب حاجة مجانية لشرح SPRO خطوة بخطوة.
- **ZaranTech DotCom** — *SAP FICO (Finance & Controlling) Full Course* في فيديو واحد **5 ساعات و33 دقيقة**: company codes، document types، posting keys، GL/AP/AR، وشرح إعدادات. مجاني بالكامل على يوتيوب.
- **SAP** (القناة الرسمية) و**SAP Technology** و**SAP HANA Academy** — الشروحات الرسمية، وDevtoberfest وCodeJam للتطوير.
- **SAP Journey** — قناة مخصصة للمبتدئين اللي مش قادرين يدفعوا، وفيها شرح تركيب نسخ IDES على اللابتوب. **تحذير:** الفيديوهات دي غالباً بتشتغل على صور غير مرخّصة، خد الشرح وسيب الصورة.

**بلوجات ومقالات**
- **SAP PRESS Blog** — *What to Know About the SAP S/4HANA Trial System*: أوضح مقارنة بين trial المشترك (مجاني) والـFAA (استضافة بفلوس).
- **ojayo.com** — *SAP S/4HANA Free Trial 2026: How to Get It and What to Practice*: خطوات التسجيل + 5 تمارين تعملها أول أسبوع في الـtrial المجاني.
- **SAP Community — Beginner Corner**: *Free SAP Certification and practice systems for students & lecturers* (أبريل 2025): إعلان Student Edition وشروطه.
- **IDES24 Blog** و**ERProof** — تفصيل أسعار وأحكام مزودي الـIDES. (مواقع شركات، بس الأرقام مفيدة للمقارنة.)

**منتديات وثريدات**
- **Reddit r/SAP** — *"Trying to find S/4HANA demo system for practice?"*: الخلاصة اللي وصلها الناس: CAL أو استئجار access أو Learning Hub — مفيش حل مجاني كامل.
- **SAP Community Q&A** — ثريد فشل تفعيل trial قوالب IDES EHP8 (أكتوبر 2026).
- **SAP Community — ABAP trial blog**: إعلان إيقاف الـDeveloper Edition، وده اللي بيوضح اتجاه SAP لتقليل العروض المجانية.

**كورسات مجانية**
- **learning.sap.com** — كل الـLearning Journeys مجاناً، ومنها مسار Financial Accounting في S/4HANA Cloud.
- **openSAP (الأرشيف)** — كورسات كاملة مفتوحة.
- **SAP UCC** — أنظمة تدريسية بـS/4HANA Customizing كاملة، بس للجامعات (التفاصيل تحت).

---

## الترتيب النهائي لإسلام

| # | المسار | ليه |
|---|---|---|
| **1** | **Student Edition** (بإيميل الجامعة) | المجاني الوحيد الكامل: بيئات تدريب + شهادة + 12 شهر. ابدأ بيه النهاردة |
| 2 | S/4HANA Cloud Public trial | نظام S/4HANA حقيقي مجاناً وبلا كارت — للتعرف والتمارين، بدون SPRO |
| 3 | SAP UCC / University Alliances | لو جامعتك عضو (AUC، الإسكندرية، E-JUST، BUE، ITI، TKH) — نظام تدريسي بـcustomizing كامل، عن طريق الدكتور |
| 4 | CAL — S/4HANA 2025 FAA | المسار المضمون لSPRO، بس **بفلوس استضافة** (~€3/س). خيار تاني بموافقتك |
| 5 | CAL — IDES EHP8 (ECC 6.0) | نفس تكلفة الاستضافة + خطر فشل التفعيل |
| 6 | SAP BTP ABAP trial | مجاني بس مالوش علاقة بـFICO |
| 7 | IDES مستضاف | مدفوع = خارج الشروط |
| 8 | ABAP Developer Edition / ECC على VM | مش متاح / غير قانوني |

**المسار المختار:** 1 + 2 (مجاني 100%)، وبعدهم 3 لو جامعتك عضو. رقم 4 مش هيتعمل غير لما تقول إنك موافق تدفع/تستخدم كارت — لأنه الوحيد اللي بيضمن SPRO.

---

## خطوات مسار CAL — من الصفر لأول SPRO (مش مجاني 100%)

> **قبل ما تبدأ:** المسار ده بيدي SPRO كامل، بس **بيحتاج كارت** للتحقق في Google Cloud، والاستضافة بتتحسب بالساعة (~€3). الكريدت المجاني بيغطي ~90 ساعة، وبعدها بتدفع. لو مش موافق على ده، اقف هنا واشتغل على Student Edition + الـPublic trial.

> الوقت المتوقع: **3–4 ساعات** (منها 2 ساعة نشر بيشتغل لوحده). متوقع إن حاجة تفشل — الخطوات تحت فيها حلول الأخطاء الشائعة.

### المرحلة 0 — حساب SAP.com (10 دقايق)

1. افتح `https://www.sap.com/account.html` واضغط **Get a free account** (أو Create account).
2. املأ: الإيميل، الاسم **بحروف لاتينية** (مهم — الأسماء العربية بتعمل مشاكل في CAL)، الدولة، الباسورد.
3. اقبل الشروط، وفعّل الحساب من لينك الإيميل.
4. ده حساب **P-user** (جمهور) — كفاية للـ30-day trial، مش محتاج S-user.

**مشكلة شائعة:** SAP بتسأل على *Business e-mail* وبتقبلش Gmail/Outlook أحياناً. لو رفض: جرّب إيميل الشغل، أو إيميل على دومين خاص.

### المرحلة 1 — Google Cloud + الكريدت (30–40 دقيقة)

1. افتح `https://console.cloud.google.com` وسجّل بحساب Google.
2. اضغط **Start free** / **Get started for free** → اختار الدولة → املأ بيانات الفاتورة (كارت للتحقق فقط؛ مش هيتخصم منه خلال الـtrial) → هياخد **$300 كريدت لمدة 90 يوم**.
3. **أنشئ مشروع:** القائمة → *IAM & Admin* → *Create Project* → الاسم `sap-fico-lab` → Create. سجّل **Project ID**.
4. **فعّل الـAPIs:** *APIs & Services* → *Library* → دوّر وفعّل:
   - **Cloud Resource Manager API**
   - **Compute Engine API**
5. **Service Account:** *IAM & Admin* → *Service Accounts* → **Create service account** → الاسم `cal-deploy` → Create and continue.
6. **الأدوار (مهمة جداً — CAL بيفشل من غيرها):**
   - `Compute Instance Admin (v1)`
   - `Compute Network Admin`
   - `Compute Security Admin`
7. **المفتاح:** افتح الـservice account → تبويب **Keys** → *Add key* → *Create new key* → **JSON** → بينزل ملف على جهازك. **خليه في مكان آمن ومتشاركوش.**
8. **الـQuota:** *IAM & Admin* → *Quotas* → اتأكد إن عندك CPUs متاحة في الـregion اللي هتختارها (الـFAA محتاج عدد vCPUs كبير). لو الـquota أقل، اطلب زيادة (بياخد وقت) أو غيّر الـregion.

### المرحلة 2 — نشر الـAppliance من CAL (30 دقيقة إعداد + ~2 ساعة انتظار)

1. افتح `https://cal.sap.com` → **Log On** بنفس حساب SAP.com.
2. من القائمة اختار **Appliance Templates** (أو Solutions) → ابحث:
   `SAP S/4HANA 2025 FPS02 Fully-Activated Appliance`
   (أو `2025 SP00` لو FPS02 مش ظاهر).
3. افتح القالب → **Create Instance** (لو فيه Advanced Mode استخدمه، عشان تتحكم في الـVM sizes).
4. **الخطوة 1 — الحساب:** اختار **Google Cloud Platform** → ارفع ملف الـJSON اللي نزّلته → اكتب **Project ID** → Next.
5. **الخطوة 2 — تفاصيل الـinstance:**
   - الاسم: `sap-fico-lab`.
   - الـRegion: الأقرب والأرخص (مثلاً `europe-west1`).
   - **الـVM sizes:** اختار **أصغر حجم مسموح** بيه القالب. وشيل الـ**RDP VM** لو مش محتاجه (بيوفر فلوس) — بس أول مرة **سيبها** لأنها أسهل طريق للدخول.
   - **Master Password:** باسورد قوي. **ده باسورد DDIC وSAP* وAdministrator.** اكتبه في مكان آمن.
   - اقبل **30-Day Trial Licenses Agreement** — **العداد بيبدأ من لحظة القبول** حتى لو وقفت النشر.
6. **Review → Create/Deploy.** الـstatus هيفضل *Deploying* حوالي **2–3 ساعات**. فيه إيميل بييجي لما يخلص.
7. **قبل ما تسيبه:** افتح **Calculate Cost** في CAL عشان تشوف التكلفة التقديرية بالساعة، وحطّ **Budget Alert** في GCP (Billing → Budgets & alerts) على مبلغ صغير (مثلاً $20) عشان تاخد إيميل لو التكلفة زادت.

**مشكلة شائعة:** فشل النشر بسبب الصلاحيات أو الـquota. الحل: راجع الأدوار التلاتة في المرحلة 1، وتأكد إن الـAPIs مفعّلة، وإن الـregion فيه capacity.

### المرحلة 3 — أول دخول (15 دقيقة)

**الطريقة (أ) — RDP، الأسهل:**
1. في CAL: **Appliances** → افتح الـappliance → **Connect**.
2. في نافذة *Connect to the Appliance* اختار سطر **Virtual Machine: Windows Remote Desktop** → **Connect**.
3. نزّل ملف الـ`.rdp` وافتحه → **Username:** `Administrator` · **Password:** الـmaster password.
4. هتلاقي على الديسكتوب: **SAP Logon / SAP GUI for Windows** وSAP Business Client والمتصفحات وصفحة Welcome فيها كل بيانات الدخول.

**الطريقة (ب) — SAP GUI على لابتوبك:**
1. نزّل **SAP GUI for Windows 8.10** من صفحة **SAP Developer Trials and Downloads** (قسم *SAP GUI Family*)، حجمه ~549 MB، مجاني.
2. ثبّته (Next → Next → Finish). لو طلب restart اعمله.
3. في CAL: نفس نافذة **Connect** فيها سطر:
   `SAP GUI | SID: S4H | Instance Number: 00 | Client: 100` → اضغط **Connect** وهيفتح الـSAP GUI عندك على الاتصال جاهز.
4. لو حبيت تضيفه بإيدك: افتح **SAP Logon** → *New Item* → *Next* → **User specified system**:
   - Description: `S4H CAL`
   - Application Server: **الـExternal IP** بتاع VM الـABAP/HANA (من صفحة الـappliance في CAL)
   - System Number: `00`
   - System ID: `S4H`
5. **شاشة الدخول:** Client `100` · User `DDIC` · Password: الـmaster password.

**الطريقة (ج) — من المتصفح من غير أي تثبيت:**
`https://<External IP>:44301/sap/bc/gui/sap/its/webgui/#`

**Fiori:** محتاج تعديل ملف الـhosts على ويندوز (Notepad **As Administrator**):
`C:\Windows\System32\drivers\etc\hosts` → ضيف سطر واحد فيه الـIP والاسمين:
`<External IP>   vhcal4hcs.dummy.nodomain vhcal4hcs`
وبعدها افتح:
`https://vhcals4hcs.dummy.nodomain:44301/sap/bc/ui5_ui5/ui2/ushell/shells/abap/FioriLaunchpad.html`

**مشكلة شائعة:** شهادة SSL غير موثوقة → اقبل الاستثناء (Advanced → Proceed). ده طبيعي، الشهادات self-signed.

### المرحلة 4 — تجهيز النظام للتدريب على FICO (نص ساعة، وأهم مرحلة)

النظام بييجي "زي ما الشركة سابته" — يعني فترات محاسبية قديمة ويوزرز ديمو مقفولة. لو ما عملتش الخطوات دي هتضرب في أخطاء مش مفهومة وتفتكر إن النظام باظ.

1. **ادخل بـDDIC** (Client 100).
2. **افتح صلاحياتك:** tCode `SU01` → ابحث عن يوزر ديمو زي `S4H_FIN_...` أو أنشئ يوزر باسمك → تبويب **Roles/Profiles** → ضيف profile `SAP_ALL` (بيئة تدريب، مفيش مشكلة) → Save. أو ببساطة unlock الـdemo users وغيّر باسوردهم من `Welcome1`.
3. **اختبر SPRO:** اكتب `SPRO` → **SAP Reference IMG** → لو فتح، تمام. لو ظهر *"You are not authorized"* → صلاحياتك ناقصة، ارجع لخطوة 2.
4. **افتح فترات FI:** tCode `OB52` → افتح الفترات للشركة `1710` للسنة الحالية (من الشهر 1 لـ 12). من غير كده أي قيد محاسبي هيرفض.
5. **افتح فترة المخزون (لو هتلمس MM):** tCode `MMPV` → الشركة `1710` → الشهر الحالي → Execute.
6. **تمرينك الأول الحقيقي:** أنشئ **Company Code** جديد من SPRO (IMG → Enterprise Structure → Definition → Financial Accounting → Define, copy, delete, check company code → Copy من `1710`). ده بيثبتلك إن الـconfig شغال فعلاً.

### المرحلة 5 — التحكم في التكلفة (5 دقايق، وبيوفر مئات)

- **Suspend** الـappliance من CAL بعد كل جلسة مذاكرة. الكومبيوت بيقف والفلوس بتقف (التخزين بس بيفضل).
- **Budget alert** في GCP على $20 — أول ما توصلك رسالة، راجع الساعات.
- **بعد 30 يوم:** النظام بيتوقف (Suspended) لكن **CAL مش بيوقف الفاتورة** — لازم **Terminate** بنفسك.
- قبل الـTerminate: نزّل أي حاجة عايز تحتفظ بيها (screenshots، ملاحظاتك، documents من SPRO).
- **حساب سريع:** 3 يورو/ساعة ≈ 30 ساعة أسبوعياً ≈ €360/شهر. 2 ساعة/يوم ≈ €180. كريدت $300 بيغطي ~85–100 ساعة → **خلّي هدفك 90 ساعة منظمة** مش 30 يوم مفتوحين.

### المرحلة 6 — خطة 30 يوم FICO (90 ساعة)

| الأسبوع | المحتوى | مخرجاتك |
|---|---|---|
| 1 | Enterprise structure + GL: company code، chart of accounts، fiscal year، document types، posting keys، field status | قيود GL في شركتك الجديدة |
| 2 | AP/AR: vendor/customer master، invoice، payment، automatic payment (F110)، dunning | دورة شراء كاملة من أمر شراء لدفعة |
| 3 | Asset Accounting: asset classes، acquisition، depreciation (AFAB)، retirement | أصل كامل من الشراء للإهلاك للاستبعاد |
| 4 | CO: cost centers، internal orders، distribution/assessment، product costing basics + period-end close | توزيع تكاليف + إغلاق شهر |

كل جلسة: سجّل الـsteps اللي عملتها في ملف عندك (ده اللي هيرجعله في الشغل الحقيقي)، واقفل الـappliance بعدها.

---

## المسار البديل: ECC 6.0 EHP8 IDES على CAL

لو S/4HANA مقفول لأي سبب، نفس الخطوات بالحرف مع تغييرين:

1. في CAL ابحث عن القالب:
   **`IDES EHP8 FOR SAP ERP 6.0 on SAP ASE, June 2021`** (معلّم **TRIAL**).
2. باقي المراحل زي ما هي (GCP + service account + deploy + Connect). الـ**SID ورقم الـinstance** بيظهروا في نافذة **Connect** وفي الـGetting Started Guide بتاع القالب — مش `S4H/00` زي الـS/4.
3. الدخول: من الـRDP أو SAP GUI → Client `000` أو `001` → User `DDIC` أو `SAP*` → الباسورد اللي حددته.
4. **الفرق في التدريب:** ECC بيدي classic GL/AP/AR/AA وCO بنفس المنطق، بس من غير Universal Journal ولا Fiori apps الحديثة. الـSPRO فيه كامل.

**قبل ما تعتمد عليه:** جرّب التفعيل بدري. فيه بلاغ على SAP Community إن القالب بيرجع *"not able to provide the requested solution at this time"* من أكتوبر 2026 — يعني ممكن تضيّع يوم في محاولة تنشر ومتنشرش.

**ليه مش VM على اللابتوب؟** تثبيت ECC من الصفر محتاج: ميديا SAP من Software Center (بحساب S-user وترخيص)، ترخيص من SAP، SWPM، داتابيز (ASE أو HANA)، 200+ جيجا مساحة، 16–32 جيجا رام، ويومين شغل على الأقل. **ومن غير ترخيص النظام بيقفل.** مفيش نسخة "free" قانونية. اللي بيتباع على النت كـ"IDES VM" إما مقرصن أو ناقص أو مصاب.

---

## اللي مش هينفع (مباشرة)

- **S/4HANA على اللابتوب نفسه:** لأ. الـFAA محتاج سيرفر بـ256 جيجا رام تقريباً. أي حد بيقول غير كده بيبيعك وهم.
- **SPRO في الـS/4HANA Cloud Public trial:** لأ. ممنوع customizing وممنوع master data وممنوع ترفع بياناتك.
- **ABAP Developer Edition:** اتشالت نهائياً في نوفمبر 2026، ومكانش فيها FICO.
- **"SAP VM" أو "IDES ISO" من موقع مش SAP:** مخالفة حقوق + مالوير. لو نزّلت حاجة زي كده قبل كده، امسحها.
- **SAP GUI لوحده:** واجهة مش بيئة.
- **بيئة مجانية 100% فيها SPRO:** مش موجودة. أي حد يقولك إن فيه "S/4HANA مجانية بصلاحيات كاملة" من غير استضافة أو اشتراك، بيبيعك كورس أو بيوديك لنسخة مقرصنة.

## حاجات مش متأكد منها (خد بالك)

1. **هل الـ30-day trial بيتكرر لنفس الحساب؟** مش موثق. الـFAQ بيقول إن الـtrial بيبدأ وينتهي مرة، ومش بيقول إنه بيتجدد.
2. **هل CAL trial متاح لمصر؟** مفيش مصدر بيحدد دول ممنوعة؛ الـtrial مبني على حساب SAP.com + حساب سحابة، ومفيش شرط جغرافي معلن.
3. **سعر الاستضافة الفعلي** بيتغير حسب الـregion وحجم الـVM؛ الرقم €3/ساعة تقدير من محتوى SAP التعليمي، والرقم الحقيقي في **Calculate Cost** جوه CAL.
4. **قالب IDES EHP8** ممكن يكون مقفول حالياً (بلاغ أكتوبر 2026).
5. **SAP بترفض إيميلات مجانية** في تسجيل الـtrial أحياناً (تقارير مستخدمين، مش سياسة معلنة).
6. **Student Edition** محتاج إثبات قيد حقيقي؛ لو مفيش قيد، متحسبهوش في الخطة.
7. **الاتجاه العام:** SAP بتقلل العروض المجانية (سحبت ABAP trial نهائياً في 2026). ممكن الـFAA trial يتغير أو يتقفل، فخد نسختك من التدريب دلوقتي.

---

## المصادر (كلها اتفتحت واتأكدت في 31 ديسمبر 2026)

**S/4HANA FAA + CAL**
- Getting Started Guide — SAP S/4HANA 2025 (SP00) Fully-Activated Appliance (v1.0, 2025-12-02): https://caldocs.cfapps.eu01.hana.ondemand.com/caldocs/help/1a264e32-a314-4578-bad7-83acc155d28b_Getting_Started_Guide_v21.pdf
- FAQ for Trial Appliance Templates (30-day trial، التكلفة، القيود): https://pages.community.sap.com/topics/cloud-appliance-library/appliance-templates-faq/faq-trial-templates
- SAP Learning — Deploying a Sandbox System (~3 يورو/ساعة): https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-private-edition/deploying-a-sandbox-system_a25d045d-9424-4c6a-a4e6-6a843272bfa6
- SAP Learning — Exploring System Landscapes (الـtrial المجاني 30 يوم): https://learning.sap.com/courses/implementing-sap-s-4hana-cloud-private-edition/exploring-system-landscapes_a9e94a19-4917-4f3c-b50a-774f1e80cbd0
- SAP Cloud Appliance Library (قوالب 2025 FPS02/FPS01/SP00 + قالب IDES EHP8): https://cal.sap.com/
- SAP S/4HANA Cloud Private Edition trial: https://www.sap.com/products/erp/s4hana-private-edition/trial.html
- Demo Guides للـFAA (سيناريوهات Finance): https://community.sap.com/t5/technology-blog-posts-by-sap/sap-s-4hana-fully-activated-appliance-demo-guides/ba-p/13389412
- AWS — تقدير تكلفة نشر الـFAA ($1,647/شهر): https://aws.amazon.com/blogs/awsforsap/automated-sap-s4hana-fully-activated-appliance-deployment/

**S/4HANA Cloud Public trial**
- صفحة الـtrial (30 يوم، مشتركة، finance scenarios، تجديد): https://www.sap.com/products/erp/s4hana/trial.html
- Trial FAQ (2026-02-05): https://www.sap.com/documents/s4hana-public-cloud-trial-faqs-1276934

**SAP GUI**
- SAP Developer Trials and Downloads (SAP GUI Family، 8.10، 549.4 MB): https://www.sap.com/products/try-sap/trials-downloads.html
- SAP Support Portal — Software Downloads (S-user + صلاحية Software Download): https://support.sap.com/en/my-support/software-downloads.html

**Google Cloud**
- Free Trial ($300 / 90 يوم): https://docs.cloud.google.com/free/docs/free-cloud-features
- CAL — متطلبات GCP (الـAPIs وأدوار الـservice account ومفتاح JSON): https://caldocs.cfapps.eu01.hana.ondemand.com/caldocs/help/GCP_FAQs.pdf

**ABAP Developer Edition**
- سحب AS ABAP 7.5x Developer Edition في 30 سبتمبر 2026: https://community.sap.com/t5/technology-blog-posts-by-sap/abap-cloud-developer-trial-2023-available-now/bc-p/14211548
- إيقاف ABAP Cloud Developer Trial نهائياً من 17 نوفمبر 2026: https://community.sap.com/t5/technology-blog-posts-by-sap/abap-cloud-developer-trial-2025-available-now/ba-p/14376009

**SAP Learning**
- learning.sap.com (كورسات مجانية): https://learning.sap.com/
- Student Edition (مجاني بإثبات قيد): https://learning.sap.com/free-student-edition
- Learning Journey للـFinancial Accounting في S/4HANA Cloud: https://learning.sap.com/learning-journeys/implementing-financial-accounting-in-sap-s4hana-cloud
- SAP Learning Hub Help Center (النسخ والبيئات والمحاولات): https://learninghub.sap.com/documentation

**BTP / Business One**
- BTP ABAP trial (90 يوم، instance مشتركة): https://community.sap.com/t5/technology-blog-posts-by-sap/get-started-with-sap-business-ai-platform-abap-environment-trial-account-vs/ba-p/13663694
- SAP Business One Cloud — trial بدون ترخيص عن طريق شريك: https://help.sap.com/docs/SAP_BUSINESS_ONE_CLOUD_GUIDES/cd6ee6810dbf4eda8f6a96a10285b852/b9396d8756f04afebbe12f00b7185a71.html

**IDES / ECC**
- SAP History: IDES — The Model Company: https://news.sap.com/2024/09/sap-history-ides-model-company/
- رد SAP Community: IDES للعملاء والشركاء فقط (2009): https://community.sap.com/t5/enterprise-resource-planning-q-a/i-want-to-buy-ides-ecc-6-0-software-can-anyone-please-guide-me/qaq-p/6278708
- بلاغ فشل تفعيل trial قوالب IDES EHP8 (أكتوبر 2026): https://community.sap.com/t5/technology-q-a/trial-activation-fails-for-ides-ehp8-templates-quot-not-able-to-provide-the/qaa-p/14504646/highlight/true
- SAP Business Suite 7 — نهاية الـmainstream maintenance 2027 والـextended لحد 2030: https://assets.dm.ux.sap.com/sap-user-groups/pdfs/261020_managing_sap_business_suite_7_extended_maintenance.pdf

**أسعار IDES المستضاف (مصدر مستقل)**
- مراجعة مزودي SAP IDES بالأسعار: https://erproof.com/sap-ides/

---

## ملحق أ — إعدادات VM والشبكة بالتفصيل (لو أي مسار احتاج VM)

**أول حاجة:** المسار الموصى به (CAL) **مش محتاج VM خالص** — لا VMware ولا VirtualBox. النظام كله في السحابة، وإنت عندك SAP GUI أو متصفح بس. الملحق ده للطرق اللي فيها VM (زي أي نظام SAP تجيبه بعدين بترخيص، أو بيئة اختبار محلية).

### 1) اختار نوع الـnetwork adapter

| النوع | إمتى تستخدمه | العيوب |
|---|---|---|
| **NAT (VMnet8)** | الافتراضي والأسهل. الـVM بتاخد IP من DHCP بتاع VMware وتشوف النت من خلال الهوست | أجهزة تانية في الشبكة مش بتوصلها (إلا بـport forwarding) |
| **Bridged (VMnet0)** | لو عايز الـVM تبقى زي جهاز مستقل على الراوتر | أكتر إعداد بيفشل، لأنه بيربط بـadapter غلط |
| **Host-only (VMnet1)** | الهوست والـVM بس، من غير نت | مفيش إنترنت ولا تحديثات |

### 2) الخطوات اللي بتخليها تشتغل

1. **VM Settings → Network Adapter → NAT** (أو Bridged).
2. شغّل الـVM، وجوّه نفّذ:
   - لينكس: `ip addr`
   - ويندوز: `ipconfig`
   ولاحظ الـIP والـgateway.
3. **لو مفيش IP خالص:** VMware → *Edit* → **Virtual Network Editor** → اختار **VMnet8** → اتأكد إن **Connect a host virtual adapter** و**DHCP** مفعّلين → **Restore Defaults**.
4. **لو الـIP في subnet مختلف عن المتوقع:** يا تغيّر subnet الـVMnet8 من *Virtual Network Editor*، يا تثبّت IP يدوي جوه الـVM على نفس الـsubnet.
5. **لو Bridged مش شغال:** *Virtual Network Editor* → **VMnet0** → **Bridged to:** اختار كارت الشبكة الصح (Wi-Fi أو Ethernet) — **Automatic** مش دايماً بيختار صح.
6. **اختبر:** من الهوست `ping <IP الـVM>`، ومن الـVM `ping 8.8.8.8` (نت) و`ping <IP الهوست>`.
7. **لو محتاج توصل من الهوست لخدمة جوه الـVM:** NAT → *Virtual Network Editor* → **Add port forwarding** (مثلاً 3200 → 3200، 44301 → 44301).
8. **جدار الحماية:** Windows Defender Firewall → *Allow an app through firewall* → اسمح للـVMnet، أو اقفل الفلتر على الشبكة الخاصة.
9. **ثبّت VMware Tools** جوه الـVM (بيظبط الشبكة والـclipboard ونقل الملفات).

### 3) الأخطاء الكلاسيكية مع أنظمة SAP على VM

- **IP ثابت جوه الـimage:** صور SAP بتيجي أحياناً بـIP ثابت (مثلاً `192.168.xxx.xxx`) مش متوافق مع VMnet8 عندك. الحل: تعدّل subnet الـVMnet8 أو تغيّر IP الجيست.
- **الـhosts file:** النظام بيعرف نفسه بـhostname معين. لازم الـhostname ده يتحل لنفس الـIP، وإلا SAP GUI بيفتح ويقفل فوراً أو بيقول "partner not reached".
- **رقم الـinstance = البورت:** instance `00` معناه 3200/3300، و`01` معناه 3201/3301. لو الرقم غلط في SAP Logon، الاتصال بيفشل.
- **DNS مش موجود:** استخدم `/etc/hosts` (لينكس) أو `C:\Windows\System32\drivers\etc\hosts` (ويندوز) بدل DNS.
- **وقت الجهاز:** فرق الوقت بين الهوست والـVM بيكسر الـSSL والـtickets. ظبّط NTP أو الوقت يدوي.
