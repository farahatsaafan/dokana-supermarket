# 🛒 Dokana — Automated E-Commerce Supermarket & AI Chatbot

> 🌐 **[Live Demo](https://farahatsaafan.github.io/dokana-supermarket/)**

An interactive e-commerce supermarket web application integrated with end-to-end **n8n workflow automation** for order processing, real-time inventory management, and customer support.

### Key Highlights
- **Interactive Shopping Cart:** Product browsing, quantity/add-on selection, and order confirmation.
- **Automated Order & Inventory Pipeline (n8n):** Logs orders to **Google Sheets**, deducts stock in real time, and sends instant **Telegram** alerts to the fulfillment team.
- **Low-Stock Monitoring:** Scheduled daily checks with automated email notifications.
- **Embedded AI Customer Chatbot:** Answers customer questions directly inside the storefront.

---
# 🛒 دكانة | Dokana

نظام سوبر ماركت إلكتروني متكامل، يجمع بين واجهة تسوق تفاعلية ونظام أتمتة كامل مبني على **n8n** لإدارة الطلبات والمخزون وخدمة العملاء بدون أي تدخل يدوي.

---

## ✨ نظرة عامة

الموقع بيسمح للعميل يتصفح المنتجات، يضيفها لسلة تسوق، ويأكد الطلب. من لحظة التأكيد، سلسلة كاملة من العمليات بتشتغل تلقائيًا في الخلفية: حفظ الطلب، تحديث المخزون، إشعار فريق العمل، وكل ده من غير أي تدخل بشري.

## 🚀 المميزات

| الميزة | الوصف |
|---|---|
| 🛍️ سلة تسوق تفاعلية | إضافة منتجات، اختيار كميات وإضافات، وتعديل الطلب قبل التأكيد |
| 📊 مزامنة تلقائية مع Google Sheets | كل طلب بيتحفظ فورًا في شيت مخصص، والمخزون بيتحدث لحظيًا |
| 📉 خصم المخزون التلقائي | كمية كل منتج بتتناقص أوتوماتيكيًا مع كل عملية بيع |
| 📲 إشعارات Telegram | فريق التجهيز بيستقبل تفاصيل كل طلب لحظة وصوله |
| ⚠️ تنبيهات المخزون المنخفض | فحص يومي مجدول، وإيميل تلقائي عند اقتراب أي صنف من النفاد |
| 🤖 شات بوت ذكي | مساعد افتراضي مدمج بالموقع، مدعوم بالذكاء الاصطناعي، يرد على استفسارات العملاء |

---

## 🧱 التقنيات المستخدمة

- **الواجهة الأمامية:** HTML5, CSS3, JavaScript (Vanilla)
- **الأتمتة والتكامل:** [n8n](https://n8n.io)
- **قاعدة البيانات:** Google Sheets API
- **الإشعارات:** Telegram Bot API
- **الذكاء الاصطناعي:** OpenAI Chat Model (عبر n8n AI Agent)
- **الاستضافة:** GitHub Pages

---

## 🗺️ آلية العمل

```
                        ┌──────────────────────────────┐
                        │      واجهة الموقع (Frontend)   │
                        └───────────────┬───────────────┘
                                        │
                ┌───────────────────────┼───────────────────────┐
                ▼                       ▼                       ▼
        تأكيد طلب                  رسالة شات                جدولة يومية
                │                       │                       │
                ▼                       ▼                       ▼
        ┌───────────────┐       ┌───────────────┐       ┌───────────────┐
        │  n8n Webhook   │       │ n8n Chat Trigger│      │ n8n Schedule   │
        └───────┬────────┘       └───────┬────────┘      └───────┬────────┘
                │                        │                       │
    ┌───────────┼────────────┐           ▼                       ▼
    ▼           ▼            ▼      AI Agent                فحص المخزون
حفظ الطلب   خصم المخزون  إشعار Telegram  │                       │
    │           │            │           ▼                       ▼
    ▼           ▼            ▼      رد للعميل              إيميل تنبيه
Google Sheets  Google Sheets  Telegram
 (Orders)      (Inventory)
```

---

## ⚙️ الإعداد والتشغيل

### 1. المتطلبات
- حساب [n8n](https://n8n.io) (سحابي أو مستضاف ذاتيًا)
- حساب Google (لـ Google Sheets)
- بوت Telegram (عبر [@BotFather](https://t.me/BotFather))
- مفتاح API من [OpenAI](https://platform.openai.com)

### 2. إعداد Google Sheets
ارفع الملفين المرفقين `Inventory_Dokana.xlsx` و `Orders_Dokana.xlsx` على Google Sheets، وفعّل صلاحية "Anyone with the link – Viewer" على كل شيت.

### 3. إعداد n8n Workflows
المشروع يعتمد على 3 Workflows منفصلة:

| Workflow | الوظيفة | الـ Trigger |
|---|---|---|
| `Order Processing - Dokana` | استقبال الطلبات، حفظها، خصم المخزون، وإشعار Telegram | Webhook |
| `Low Stock Alert - Dokana` | فحص المخزون وإرسال تنبيه بريدي | Schedule (يوميًا 9 ص) |
| `Chatbot - Dokana` | الرد على استفسارات العملاء عبر الذكاء الاصطناعي | Chat Trigger |

### 4. ربط الموقع بـ n8n
بعد تفعيل (Publish) كل Workflow، حدّث الروابط التالية داخل `index.html`:

```javascript
const ORDER_WEBHOOK_URL = 'رابط webhook الطلبات هنا';
```
```javascript
webhookUrl: 'رابط chat trigger هنا',
```

### 5. النشر
ارفع `index.html` على أي استضافة ثابتة (تم استخدام GitHub Pages في هذا المشروع).

---

## 🔗 الروابط

| المورد | الرابط |
|---|---|
| 🌐 الموقع المباشر | *[https://farahatsaafan.github.io/dokana-supermarket-]* |
| 📊 شيت المخزون | *[https://docs.google.com/spreadsheets/d/1kjD4ouaI5IQwCTCEMY1N3r4vSQWU_OLT-tEnbk4C0Dc/edit?usp=sharing] *|
| 📋 شيت الطلبات | *[https://docs.google.com/spreadsheets/d/1UB9FPWHMLXyxfTacX1ynG-RQDk1DWTcBs9SR8Ei0OxU/edit?usp=sharing]* |
| ⚙️ Workflow الطلبات | *[https://drive.google.com/file/d/1OvuTtfxJK941B-C1Ar7MXXqC7ZXd2ipe/view?usp=sharing]*|
| ⚙️ Workflow تنبيه المخزون | *[https://drive.google.com/file/d/14fO24tduqE8mzawoHlyj9Bn3UYh7f2-h/view?usp=sharing]* |
| ⚙️ Workflow الشات بوت | *[https://drive.google.com/file/d/1fEJFrEyay_4_GIyrmFI2His0cq56B1Kz/view?usp=sharing]* |

---

## 📂 هيكل الملفات

```
dokana-supermarket/
├── index.html              # الموقع الكامل (واجهة + منطق السلة والطلبات)
├── Inventory_Dokana.xlsx   # نموذج بيانات المخزون
├── Orders_Dokana.xlsx      # نموذج بيانات الطلبات
└── README.md               # هذا الملف
```


---

## 👤 الفريق

تم تنفيذ هذا المشروع كجزء من مقرر أتمتة الأعمال باستخدام n8n.

