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

### 01 — صفحة الهبوط · Landing page

![Landing page](screenshots/01-landing.png)

صفحة الهبوط: عرض للمزايا الأساسية وروابط لوحة التحكم والتواصل والدعم، مع تبديل اللغة عربي/إنجليزي.
Public landing page with the core features, entry points to the dashboard and support, and a language switch.

### 02 — تسجيل الدخول · Sign-in

![Sign-in](screenshots/02-login.png)

شاشة تسجيل الدخول بالبريد الإلكتروني وكلمة المرور، وكل الأدوار تدخل منها.
Email and password sign-in, shared by every role.

### 03 — لوحة الطبيب · Doctor dashboard

![Doctor dashboard](screenshots/03-doctor-dashboard.png)

عدّادات اليوم (مكتمل، قيد الانتظار، إجمالي المواعيد)، جدول مواعيد اليوم، آخر المواعيد المكتملة، واختصار للدعوة التفاعلية.
Today's counters (completed, waiting, total appointments), today's appointments table, the latest completed appointments, and a shortcut to the live call queue.

### 04 — حجوزات الطبيب · Doctor bookings

![Doctor bookings](screenshots/04-doctor-reservations.png)

قائمة الحجوزات مع فلترة بالتاريخ والحالة وبحث، وإجراءات لكل حجز: طباعة التفاصيل، طباعة وصفة طبية، تعليم الأجزاء المكتملة، وإتمام الحجز.
Bookings list with date and status filters and search, and per-booking actions: print details, print a prescription, mark completed parts, complete the booking.

### 05 — ملف المريض · Patient file

![Patient file](screenshots/05-doctor-client-file.png)

بيانات المريض (تاريخ الميلاد، السن، الطول، الوزن، العنوان، الوظيفة، الأمراض المزمنة، الملاحظات) وتاريخ مرضي بكل زيارة وحالتها.
Patient details (date of birth, age, height, weight, address, job, chronic diseases, notes) and a visit history with the status of each visit.

### 06 — التقارير · Reports

![Reports](screenshots/06-doctor-reports.png)

ملخص الحجوزات والملخص المالي، وتفصيل حسب نوع الفاتورة وطريقة الدفع، مع تصدير PDF.
Bookings and financial summaries, breakdowns by invoice type and payment method, with PDF export.

### 07 — المالية · Billing

![Billing](screenshots/07-doctor-financials.png)

إجمالي الإيراد والمحصّل والمتبقي، وحالة كل فاتورة (غير مدفوعة، مدفوعة جزئيًا، مدفوعة) مع طريقة الدفع.
Revenue, collected and remaining totals, and each invoice's status (unpaid, partially paid, paid) with its payment method.

### 08 — الخريطة التشريحية التفاعلية (2D) · Interactive anatomical map (2D)

![Anatomical map](screenshots/08-anatomical-body-map.png)

تسجيل موضع الشكوى ونوعها على الجسم: أوضاع أمامي/خلفي/جانبي، تكبير، اختيار منطقة، وأنواع حالات (ألم، احمرار، تورم، إفرازات، إصابة). خريطة تفاعلية ثنائية الأبعاد، وليست موديل 3D.
Record the complaint's position and type on the body: front, back and side views, zoom, region selection, and case types (pain, redness, swelling, discharge, injury). An interactive 2D map, not a 3D model.

### 09 — المساعدون · Assistants

![Assistants](screenshots/09-doctor-assistants.png)

إدارة المساعدين المرتبطين بحساب الطبيب: إضافة وتعديل وحذف.
Managing the assistants linked to the doctor's account: add, edit and delete.

### 10 — الأطباء الفرعيون · Sub-doctors

![Sub-doctors](screenshots/10-doctor-sub-doctors.png)

الأطباء الفرعيون المرتبطون بالطبيب الأساسي.
Sub-doctors attached to the main doctor.

### 11 — لوحة المساعد · Assistant dashboard

![Assistant dashboard](screenshots/11-assistant-dashboard.png)

لوحة المساعد: نفس عدّادات التشغيل، إجراءات سريعة (حجز موعد جديد، إضافة عميل)، وزر تفعيل/إيقاف الاستدعاء الصوتي.
The assistant dashboard: the same operational counters, quick actions (new booking, new client), and a toggle for voice calling.

### 12 — حجوزات المساعد · Assistant bookings

![Assistant bookings](screenshots/12-assistant-reservations.png)

قائمة الحجوزات من حساب المساعد بنفس أدوات الفلترة والإجراءات.
The bookings list as seen from an assistant account, with the same filters and actions.

### 13 — لوحة الأدمن · Admin panel

![Admin panel](screenshots/13-admin-doctors.png)

إدارة الأطباء والعيادات: خطة الاشتراك وحالته (نشط / منتهي)، وعدد المساعدين والعملاء لكل عيادة. هذه الشاشة توضح أن المنصة SaaS متعدد العيادات.
Doctors and clinics management: subscription plan and status (active / expired), with assistant and client counts per clinic. This screen shows the multi-tenant SaaS model.

---

<sub>TAFRA TECH · <https://clinic.tafratech.com></sub>
