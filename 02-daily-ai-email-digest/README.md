# Daily AI email digest → Telegram

**English** · [العربية](#العربية)

Every morning at 08:00 this n8n workflow:

1. reads the emails that arrived in Gmail in the last 24 hours (up to 50),
2. turns them into one list (sender, subject, preview),
3. asks OpenAI to sort them into **Urgent**, **To do soon** and **FYI**,
4. sends that short digest to the owner on Telegram,
5. or, if nothing came in, sends "no new emails".

The owner reads one message on their phone instead of opening 40 emails.

## Diagram

```mermaid
flowchart LR
    A[Schedule<br/>every day 08:00] --> B[Gmail: last 24h emails]
    B --> C[Code: build digest input]
    C --> D{Any new emails?}
    D -- yes --> E[OpenAI: summarize<br/>Urgent / To do / FYI]
    E --> F[Telegram: send digest]
    D -- no --> G[Telegram: inbox quiet]
```

```
08:00 ─► Gmail (last 24h) ─► Build list ─► Any emails? ─yes─► OpenAI summary ─► Telegram digest
                                               └─no─► Telegram "no new emails"
```

## Setup (about 10 minutes)

1. **Import:** in n8n, open *Workflows → Import from File* and pick `daily-ai-email-digest-workflow.json`.
2. **Telegram bot:** in Telegram, talk to **@BotFather**, send `/newbot`, and copy the bot token. Send any message to your new bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` and copy `chat.id`. That is your chat ID.
3. **Credentials:** add *Gmail OAuth2*, *OpenAI API* and *Telegram API* (the bot token) credentials, and select them in the nodes that show a red warning.
4. **Replace placeholders:**
   - `YOUR_TELEGRAM_CHAT_ID` in both Telegram nodes
   - `DIGEST_LANGUAGE` in the *Summarize with AI* prompt (for example `Arabic` or `English`)
5. **Time zone:** open *Workflow settings → Timezone* and pick the client's time zone so 08:00 is their morning. Change the hour in the Schedule node if needed.
6. **Test:** click *Test workflow* once, check Telegram, then **activate** it.

### Easy upgrades to sell
- Summarize **Google reviews**, **WhatsApp Business** messages or **support tickets** instead of email.
- Send the digest to a **Slack** or **WhatsApp** group for the whole team.
- Let the AI **draft replies** for the urgent emails and save them in Gmail drafts.
- Swap OpenAI for **Claude, Gemini or a local model**.

### Cost
OpenAI `gpt-4o-mini` costs well under 1 US cent per daily digest. n8n self-hosted is free.

---

<div dir="rtl">

## العربية

# ملخص يومي للبريد بالذكاء الاصطناعي ← تيليجرام

كل صباح الساعة 08:00 يقوم هذا الـ Workflow في n8n بما يلي:

1. يقرأ الرسائل التي وصلت إلى Gmail خلال آخر 24 ساعة (حتى 50 رسالة)،
2. يجمعها في قائمة واحدة (المرسل، الموضوع، مقتطف من النص)،
3. يطلب من OpenAI ترتيبها إلى **عاجل** و**للتنفيذ قريباً** و**للعلم**،
4. يرسل هذا الملخص القصير لصاحب العمل على تيليجرام،
5. وإذا لم تصل أي رسالة، يرسل "لا توجد رسائل جديدة".

يقرأ صاحب العمل رسالة واحدة على هاتفه بدلاً من فتح 40 رسالة.

## المخطط

</div>

```
08:00 ─► Gmail (آخر 24 ساعة) ─► تجهيز القائمة ─► رسائل جديدة؟ ─نعم─► ملخص OpenAI ─► ملخص على تيليجرام
                                                       └─لا─► تيليجرام "لا توجد رسائل جديدة"
```

<div dir="rtl">

## خطوات الإعداد (حوالي 10 دقائق)

1. **الاستيراد:** في n8n افتح *Workflows ← Import from File* واختر الملف `daily-ai-email-digest-workflow.json`.
2. **بوت تيليجرام:** في تيليجرام تحدّث مع **@BotFather** وأرسل `/newbot` وانسخ رمز البوت (Token). أرسل أي رسالة للبوت الجديد، ثم افتح `https://api.telegram.org/bot<TOKEN>/getUpdates` وانسخ قيمة `chat.id`، فهذا هو معرّف المحادثة.
3. **بيانات الربط (Credentials):** أضف ربط *Gmail OAuth2* و*OpenAI API* و*Telegram API* (رمز البوت)، واخترها في العقد التي تظهر عليها علامة تحذير حمراء.
4. **استبدل القيم المؤقتة:**
   - `YOUR_TELEGRAM_CHAT_ID` في عقدتي تيليجرام
   - `DIGEST_LANGUAGE` في نص عقدة *Summarize with AI* (مثلاً `Arabic` أو `English`)
5. **المنطقة الزمنية:** افتح *Workflow settings ← Timezone* واختر منطقة العميل حتى تكون الساعة 08:00 صباحاً عنده. يمكنك تغيير الساعة من عقدة Schedule.
6. **التجربة:** اضغط *Test workflow* مرة واحدة وتحقق من تيليجرام، ثم **فعّل** الـ Workflow.

### إضافات يمكن بيعها
- تلخيص **تقييمات Google** أو رسائل **واتساب للأعمال** أو **تذاكر الدعم** بدلاً من البريد.
- إرسال الملخص إلى مجموعة **Slack** أو **واتساب** للفريق كله.
- جعل الذكاء الاصطناعي **يكتب مسودات ردود** للرسائل العاجلة ويحفظها في Gmail.
- استبدال OpenAI بـ **Claude أو Gemini أو نموذج محلي**.

### التكلفة
تكلفة نموذج `gpt-4o-mini` أقل من سنت أمريكي واحد لكل ملخص يومي، وn8n مجاني عند تشغيله على خادمك.

</div>
