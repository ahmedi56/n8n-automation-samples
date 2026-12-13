# Lead capture: website form → Google Sheets + instant email reply

**English** · [العربية](#العربية)

Every time someone fills in the contact form on a website, this n8n workflow:

1. receives the form data through a webhook,
2. cleans it up (trims spaces, lowercases the email, adds a timestamp and source),
3. checks the email address is valid,
4. saves the lead as a new row in Google Sheets,
5. emails the lead an instant "we got your message" reply,
6. emails the business owner a new-lead alert,
7. answers the website with a success (or "invalid email") message.

No lead is lost, and every customer gets a reply in seconds instead of hours.

## Diagram

```mermaid
flowchart LR
    A[Website form<br/>POST] --> B[Webhook]
    B --> C[Normalize lead]
    C --> D{Valid email?}
    D -- yes --> E[Save to Google Sheets]
    E --> F[Auto-reply to lead]
    E --> G[Alert the owner]
    F --> H[Respond 200 OK]
    D -- no --> I[Respond 400<br/>invalid email]
```

```
Form ─► Webhook ─► Normalize ─► Valid email? ─yes─► Google Sheets ─┬─► Auto-reply ─► 200 OK
                                     │                              └─► Owner alert
                                     └─no─► 400 "invalid email"
```

## Setup (about 10 minutes)

1. **Import:** in n8n, open *Workflows → Import from File* and pick `lead-capture-workflow.json`.
2. **Google Sheet:** create a sheet with a tab named `Leads` and this header row:
   `received_at | name | email | phone | message | source`.
   Copy the sheet ID from its URL (the long code between `/d/` and `/edit`).
3. **Credentials:** add a *Google Sheets OAuth2* credential and a *Gmail OAuth2* credential, then select them in the three nodes that show a red warning.
4. **Replace placeholders:**
   - `YOUR_GOOGLE_SHEET_ID` in *Save to Google Sheets*
   - `YOUR_BUSINESS_NAME` in *Auto-reply to lead*
   - `owner@example.com` in *Alert the owner*
5. **Connect the form:** copy the *Production URL* from the Webhook node and set it as the form's action. Field names: `name`, `email`, `phone`, `message` (optional `source`). A ready test form is in `test-form.html`.
6. **Activate** the workflow (toggle at the top right).

### Test it

```bash
curl -X POST "https://YOUR-N8N-DOMAIN/webhook/lead-intake" \
  -H "Content-Type: application/json" \
  -d '{"name":"Sara","email":"sara@example.com","phone":"+966500000000","message":"I need a quote"}'
```

Expected answer: `{"ok": true, "message": "Thanks! We received your request."}` and a new row in the sheet.

### Easy upgrades to sell
- Send the owner alert to **Telegram or WhatsApp** instead of email.
- Add an **AI node** that classifies the lead (hot / warm / spam) before saving.
- Push the lead into a **CRM** (HubSpot, Zoho, Pipedrive).

---

<div dir="rtl">

## العربية

# التقاط العملاء المحتملين: نموذج الموقع ← Google Sheets + رد فوري بالبريد

في كل مرة يملأ فيها شخص نموذج التواصل في الموقع، يقوم هذا الـ Workflow في n8n بما يلي:

1. يستقبل بيانات النموذج عبر Webhook،
2. ينظّف البيانات (يحذف المسافات، يوحّد البريد بأحرف صغيرة، ويضيف وقت الاستلام والمصدر)،
3. يتحقق من صحة البريد الإلكتروني،
4. يحفظ العميل كسطر جديد في Google Sheets،
5. يرسل للعميل رداً فورياً "استلمنا رسالتك"،
6. يرسل لصاحب العمل تنبيهاً بوجود عميل جديد،
7. يرد على الموقع برسالة نجاح (أو "بريد غير صالح").

لا يضيع أي عميل، وكل عميل يحصل على رد خلال ثوانٍ بدلاً من ساعات.

## المخطط

</div>

```
نموذج الموقع ─► Webhook ─► تنظيف البيانات ─► بريد صالح؟ ─نعم─► Google Sheets ─┬─► رد تلقائي للعميل ─► 200 OK
                                                │                               └─► تنبيه لصاحب العمل
                                                └─لا─► 400 "بريد غير صالح"
```

<div dir="rtl">

## خطوات الإعداد (حوالي 10 دقائق)

1. **الاستيراد:** في n8n افتح *Workflows ← Import from File* واختر الملف `lead-capture-workflow.json`.
2. **ملف Google Sheets:** أنشئ ملفاً فيه ورقة باسم `Leads` وصف العناوين التالي:
   `received_at | name | email | phone | message | source`.
   انسخ معرّف الملف (ID) من الرابط، وهو الرمز الطويل بين `/d/` و `/edit`.
3. **بيانات الربط (Credentials):** أضف ربط *Google Sheets OAuth2* وربط *Gmail OAuth2*، ثم اخترهما في العقد الثلاث التي تظهر عليها علامة تحذير حمراء.
4. **استبدل القيم المؤقتة:**
   - `YOUR_GOOGLE_SHEET_ID` في عقدة *Save to Google Sheets*
   - `YOUR_BUSINESS_NAME` في عقدة *Auto-reply to lead*
   - `owner@example.com` في عقدة *Alert the owner*
5. **اربط النموذج:** انسخ *Production URL* من عقدة الـ Webhook وضعه كعنوان إرسال النموذج. أسماء الحقول: `name` و`email` و`phone` و`message` (و`source` اختياري). يوجد نموذج تجريبي جاهز في `test-form.html`.
6. **فعّل** الـ Workflow من الزر أعلى يمين الشاشة.

### إضافات يمكن بيعها
- إرسال تنبيه صاحب العمل عبر **تيليجرام أو واتساب** بدلاً من البريد.
- إضافة **عقدة ذكاء اصطناعي** تصنّف العميل (مهتم جداً / متوسط / رسائل مزعجة) قبل الحفظ.
- إرسال العميل إلى **نظام CRM** مثل HubSpot أو Zoho أو Pipedrive.

</div>
