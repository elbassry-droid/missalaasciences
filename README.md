<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# نظام الإدارة الذكي - سنتر مس آلاء نجيب

نظام متكامل لإدارة الطلاب والماليات مدعوم بالذكاء الاصطناعي.

## التشغيل المحلي

1. تثبيت المكتبات:
   `npm install`
2. إعداد مفتاح API في ملف `.env.local`:
   `GEMINI_API_KEY=your_key_here`
3. تشغيل التطبيق:
   `npm run dev`

## الرفع على Netlify

1. ارفع المشروع على مستودع GitHub.
2. في Netlify، اختر "Add new site" ثم "Import an existing project".
3. اختر المستودع الخاص بك.
4. تأكد من إعدادات البناء:
   - Build Command: `npm run build`
   - Publish directory: `dist`
5. **خطوة هامة:** اذهب إلى `Site configuration` > `Environment variables`.
6. أضف متغيراً جديداً:
   - Key: `GEMINI_API_KEY`
   - Value: (ضع مفتاح Gemini الخاص بك هنا)
7. اضغط على "Deploy site".