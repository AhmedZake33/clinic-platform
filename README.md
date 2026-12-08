# نظام إدارة العيادات · Clinic Management Platform

<div dir="rtl">

منصة ويب متعددة العيادات لإدارة العيادات: حجوزات ومواعيد، طابور انتظار باستدعاء صوتي، ملفات مرضى وتاريخ مرضي، تقارير وماليات، وأدوار للأدمن والطبيب والمساعد.

</div>

A multi-tenant clinic management platform: bookings, a waiting queue with voice calling, patient records, reports and billing, with admin, doctor and assistant roles.

- **Live site:** <https://clinic.tafratech.com>
- **Backend:** <https://github.com/AhmedZake33/clinic-backend>
- **Frontend:** <https://github.com/AhmedZake33/clinic-frontend>

> This repository is a showcase: an overview and screenshots. The source code lives in the two repositories linked above.

---

## العربية

<div dir="rtl">

### عن المنصة

منصة ويب لإدارة عمل العيادة من مكان واحد. كل عيادة لها حساب طبيب مستقل، وله مساعدون وأطباء فرعيون، وكل عيادة تُدار من لوحة أدمن مركزية فيها خطة الاشتراك وحالته.

هذا الريبو عرض: نظرة عامة وصور من المنصة، والكود في الريبوهين المرتبطين في الأعلى.

**الموقع الحي:** <https://clinic.tafratech.com>

### المزايا

- **حجوزات ومواعيد:** إنشاء الحجز وتعديله، بحث وفلترة بالتاريخ والحالة، حالات للحجز (قيد الانتظار، مؤكد، مكتمل، ملغي)، طباعة تفاصيل الحجز وطباعة وصفة طبية.
- **طابور انتظار تفاعلي** مع استدعاء صوتي من لوحة الطبيب أو المساعد.
- **ملف المريض والتاريخ المرضي:** بيانات المريض (تاريخ الميلاد، السن، الطول، الوزن، العنوان، الوظيفة، الأمراض المزمنة، ملاحظات) وسجل بكل زيارة فيه التشخيص والعلاج وحالة الزيارة.
- **خريطة تشريحية تفاعلية:** تسجيل موضع الشكوى ونوعها (ألم، احمرار، تورم، إفرازات، إصابة) على الجسم، بأوضاع أمامية وخلفية وجانبية وتكبير واختيار منطقة.
- **تقارير:** ملخص الحجوزات والملخص المالي، تفصيل حسب نوع الفاتورة وطريقة الدفع، وتصدير PDF.
- **ماليات وفواتير:** فاتورة حجز وفاتورة خدمات إضافية، المدفوع والمتبقي والخصم لكل فاتورة، طرق دفع (نقد، InstaPay)، وإجماليات الإيراد والمحصّل والمتبقي.
- **الأدوار:** أدمن، طبيب، مساعد، وأطباء فرعيون مرتبطون بالطبيب الأساسي.
- **اشتراكات SaaS متعدد العيادات:** لكل عيادة خطة اشتراك (شهرية / سنوية) وحالة (نشطة / منتهية)، مع عدد المساعدين والعملاء لكل عيادة في لوحة الأدمن.
- **واجهة عربي/إنجليزي** مع دعم اتجاه RTL.

### الستاك

| الطبقة | التقنيات |
| --- | --- |
| Backend | Laravel 12، PHP 8.2+، Blade، MySQL |
| Frontend | Vue 2، Vuex، Vue Router، vue-i18n، BootstrapVue، Axios، ApexCharts، ECharts، FullCalendar |
| أساس الواجهة | قالب Vuexy للوحات الإدارة (Bootstrap 4) |
| إعدادات Laravel | الجلسات والطوابير والكاش على قاعدة البيانات (database driver) |

### ملاحظات على نطاق العرض

- الخريطة التشريحية **تفاعلية ثنائية الأبعاد (2D)**: أوضاع وتكبير ومناطق قابلة للاختيار، وليست موديل ثلاثي الأبعاد.
- الواجهة عربية باتجاه RTL، لكن فيها عناصر بالإنجليزي داخل الواجهة العربية (شارات الحالة مثل `Expired` و`Active`، أسماء خطط الاشتراك، مبدّل اللغة، وسطر حقوق النشر).
- البيانات الظاهرة في الصور بيانات تجريبية.

</div>

---

## English

### Overview

A web platform that runs a clinic's daily work in one place. Each clinic has its own doctor account with assistants and sub-doctors, and every clinic is managed from a central admin panel that holds its subscription plan and status.

### Features

- **Bookings and appointments:** create and edit bookings, search and filter by date and status, per-booking status (pending, confirmed, completed, cancelled), print booking details and print a prescription.
- **Interactive waiting queue** with voice calling from the doctor or assistant dashboard.
- **Patient records and medical history:** patient details (date of birth, age, height, weight, address, job, chronic diseases, notes) plus a visit-by-visit history with diagnosis, treatment and visit status.
- **Interactive anatomical map:** record where the complaint is and what it is (pain, redness, swelling, discharge, injury) on the body, with front, back and side views, zoom and region selection.
- **Reports:** bookings and financial summaries, breakdowns by invoice type and payment method, and PDF export.
- **Billing and invoices:** booking invoices and additional-service invoices, paid, remaining and discount per invoice, payment methods (cash, InstaPay), and revenue, collected and remaining totals.
- **Roles:** admin, doctor, assistant, and sub-doctors attached to the main doctor.
- **Multi-tenant SaaS subscriptions:** every clinic has a subscription plan (monthly / yearly) and status (active / expired), with assistant and client counts per clinic in the admin panel.
- **Arabic / English UI** with RTL support.

### Stack

| Layer | Tech |
| --- | --- |
| Backend | Laravel 12, PHP 8.2+, Blade, MySQL |
| Frontend | Vue 2, Vuex, Vue Router, vue-i18n, BootstrapVue, Axios, ApexCharts, ECharts, FullCalendar |
| UI base | Vuexy admin dashboard template (Bootstrap 4) |
| Laravel setup | sessions, queues and cache on the database driver |

### Scope notes

- The anatomical map is **interactive 2D**: selectable views, zoom and regions. It is not a 3D model.
- The UI is Arabic with RTL, but some elements stay in English inside the Arabic interface (status badges such as `Expired` and `Active`, subscription plan names, the language switch, and the copyright line).
- Data in the screenshots is test data.

---

## Screenshots · صور المنصة

<div dir="rtl">

تحت كل صورة تعليق بالعربي، ثم تعليق بالإنجليزي.

</div>

Each screenshot is captioned in Arabic, then in English.

### 01 — صفحة الهبوط

![صفحة الهبوط](screenshots/01-landing.png)

<div dir="rtl">

صفحة الهبوط: عرض للمزايا الأساسية وروابط لوحة التحكم والتواصل والدعم، مع تبديل اللغة عربي/إنجليزي.

</div>

*Landing page: the public marketing page with the core features, entry points to the dashboard and support, and a language switch.*

### 02 — تسجيل الدخول

![تسجيل الدخول](screenshots/02-login.png)

<div dir="rtl">

شاشة تسجيل الدخول بالبريد الإلكتروني وكلمة المرور، وكل الأدوار تدخل منها.

</div>

*Sign-in: email and password login, shared by every role.*

### 03 — لوحة الطبيب

![لوحة الطبيب](screenshots/03-doctor-dashboard.png)

<div dir="rtl">

عدّادات اليوم (مكتمل، قيد الانتظار، إجمالي المواعيد)، وجدول مواعيد اليوم، وآخر المواعيد المكتملة، واختصار للدعوة التفاعلية.

</div>

*Doctor dashboard: today's counters (completed, waiting, total appointments), today's appointments table, the latest completed appointments, and a shortcut to the live call queue.*

### 04 — حجوزات الطبيب

![حجوزات الطبيب](screenshots/04-doctor-reservations.png)

<div dir="rtl">

قائمة الحجوزات مع فلترة بالتاريخ والحالة وبحث، وإجراءات لكل حجز: طباعة التفاصيل، طباعة وصفة طبية، تعليم الأجزاء المكتملة، وإتمام الحجز.

</div>

*Doctor bookings: the bookings list with date and status filters and search, plus per-booking actions (print details, print a prescription, mark completed parts, complete the booking).*

### 05 — ملف المريض

![ملف المريض](screenshots/05-doctor-client-file.png)

<div dir="rtl">

بيانات المريض (تاريخ الميلاد، السن، الطول، الوزن، العنوان، الوظيفة، الأمراض المزمنة، الملاحظات) وتاريخ مرضي بكل زيارة وحالتها.

</div>

*Patient file: patient details (date of birth, age, height, weight, address, job, chronic diseases, notes) and a visit history with the status of each visit.*

### 06 — التقارير

![التقارير](screenshots/06-doctor-reports.png)

<div dir="rtl">

ملخص الحجوزات والملخص المالي، وتفصيل حسب نوع الفاتورة وطريقة الدفع، مع تصدير PDF.

</div>

*Reports: bookings and financial summaries, breakdowns by invoice type and payment method, with PDF export.*

### 07 — المالية

![المالية](screenshots/07-doctor-financials.png)

<div dir="rtl">

إجمالي الإيراد والمحصّل والمتبقي، وحالة كل فاتورة (غير مدفوعة، مدفوعة جزئيًا، مدفوعة) مع طريقة الدفع.

</div>

*Billing: revenue, collected and remaining totals, and each invoice's status (unpaid, partially paid, paid) with its payment method.*

### 08 — الخريطة التشريحية التفاعلية

![الخريطة التشريحية التفاعلية](screenshots/08-anatomical-body-map.png)

<div dir="rtl">

تسجيل موضع الشكوى ونوعها على الجسم: أوضاع أمامي وخلفي وجانبي، وتكبير، واختيار منطقة، وأنواع حالات (ألم، احمرار، تورم، إفرازات، إصابة). الخريطة تفاعلية ثنائية الأبعاد وليست موديل ثلاثي الأبعاد.

</div>

*Interactive anatomical map: record the complaint's position and type on the body, with front, back and side views, zoom, region selection and case types (pain, redness, swelling, discharge, injury). The map is interactive 2D, not a 3D model.*

### 09 — المساعدون

![المساعدون](screenshots/09-doctor-assistants.png)

<div dir="rtl">

إدارة المساعدين المرتبطين بحساب الطبيب: إضافة وتعديل وحذف.

</div>

*Assistants: managing the assistants linked to the doctor's account (add, edit, delete).*

### 10 — الأطباء الفرعيون

![الأطباء الفرعيون](screenshots/10-doctor-sub-doctors.png)

<div dir="rtl">

الأطباء الفرعيون المرتبطون بالطبيب الأساسي.

</div>

*Sub-doctors: the sub-doctors attached to the main doctor.*

### 11 — لوحة المساعد

![لوحة المساعد](screenshots/11-assistant-dashboard.png)

<div dir="rtl">

لوحة المساعد: نفس عدّادات التشغيل، وإجراءات سريعة (حجز موعد جديد، إضافة عميل)، وزر تفعيل وإيقاف الاستدعاء الصوتي.

</div>

*Assistant dashboard: the same operational counters, quick actions (new booking, new client), and a toggle for voice calling.*

### 12 — حجوزات المساعد

![حجوزات المساعد](screenshots/12-assistant-reservations.png)

<div dir="rtl">

قائمة الحجوزات من حساب المساعد بنفس أدوات الفلترة والإجراءات.

</div>

*Assistant bookings: the bookings list as seen from an assistant account, with the same filters and actions.*

### 13 — لوحة الأدمن

![لوحة الأدمن](screenshots/13-admin-doctors.png)

<div dir="rtl">

إدارة الأطباء والعيادات: خطة الاشتراك وحالته (نشط أو منتهي)، وعدد المساعدين والعملاء لكل عيادة. هذه الشاشة توضح أن المنصة SaaS متعدد العيادات.

</div>

*Admin panel: doctors and clinics management with each clinic's subscription plan and status (active or expired) and its assistant and client counts. This screen shows the multi-tenant SaaS model.*

---

<sub>TAFRA TECH · <https://clinic.tafratech.com></sub>
