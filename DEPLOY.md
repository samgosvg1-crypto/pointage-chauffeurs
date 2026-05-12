# دليل النشر المجاني على السحابة

هاد الدليل راه يوريك كيفاش تنشر المشروع بالكامل مجاناً على 3 خدمات سحابية مجانية.

---

## المتطلبات

| الخدمة | الدور | السعر |
|---------|------|------|
| **GitHub** | حفظ الكود | مجاني |
| **Neon** | قاعدة بيانات PostgreSQL | مجاني |
| **Render** | الخادم (Backend API) | مجاني |
| **Vercel** | الواجهة (Frontend) | مجاني |

---

## الخطوة 1: رفع الكود على GitHub

```bash
git init
git add .
git commit -m "Pointage Chauffeurs - Ready for deploy"
git branch -M main
git remote add origin https://github.com/اسمك/pointage-chauffeurs.git
git push -u origin main
```

> إذا ما عندكش GitHub، سجّل في [github.com](https://github.com) بالبريد أو بحساب Google.

---

## الخطوة 2: قاعدة بيانات PostgreSQL على Neon

1. اذهب إلى [neon.tech](https://neon.tech)
2. سجّل بحساب Google أو GitHub (مجاني)
3. انقر **"New Project"**
4. اسميه: `pointage-db`
5. انسخ الرابط (الـ Connection String):
   ```
   postgresql://user:password@ep-xxx.us-east-1.aws.neon.tech/pointage?sslmode=require
   ```

> هاد الرابط راه تحتاجو في الخطوة 3!

---

## الخطوة 3: نشر الخادم على Render

1. اذهب إلى [render.com](https://render.com)
2. سجّل بحساب GitHub
3. انقر **"New +"** → **"Web Service"**
4. اربط ريبو GitHub ديالك
5. املأ الإعدادات:

| الخانة | القيمة |
|---------|--------|
| Name | `pointage-api` |
| Region | Oregon (US West) |
| Runtime | Node |
| Build Command | `npm install` |
| Start Command | `npm start` |
| Plan | Free |

6. أضف متغير البيئة **Environment Variables**:
   ```
   DATABASE_URL = postgresql://user:password@ep-xxx.us-east-1.aws.neon.tech/pointage?sslmode=require
   ```
   (ستبدل بالرابط الحقيقي ديالك من Neon)

7. انقر **"Create Web Service"**

> بعد النشر (تقريباً 2-3 دقائق)، راح يطلع لك عنوان الخادم مثل:
> ```
> https://pointage-api-abc123.onrender.com
> ```

---

## الخطوة 4: استخراج عنوان الخادم (VITE_API_URL)

بعد ما يكمل النشر في Render، اذهب للخادم وانسخ العنوان الكامل:

```
https://pointage-api-xxx.onrender.com/api
```

هادا هو `VITE_API_URL` ديالك! احفظو مزيان!

---

## الخطوة 5: نشر الواجهة على Vercel

1. اذهب إلى [vercel.com](https://vercel.com)
2. سجّل بحساب GitHub
3. انقر **"Add New Project"**
4. اربط ريبو `pointage-chauffeurs`
5. في إعدادات المشروع:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. انقر **"Environment Variables"** وأضف:
   ```
   VITE_API_URL = https://pointage-api-xxx.onrender.com/api
   ```
   (ستبدل `xxx` بالرقم الحقيقي ديالك من Render)
7. انقر **"Deploy"**

> بعد دقائق، راح يطلع لك عنوان الموقع مثل:
> ```
> https://pointage-chauffeurs.vercel.app
> ```

---

## الخطوة 6: الاختبار

افتح الموقع في المتصفح وجرّب إضافة عامل وتسجيل بعض الأيام!

---

## ملخص للمشروع

| الموقع | الرابط | الخدمة |
|--------|------|------|
| الواجهة | `https://votre-projet.vercel.app` | Vercel |
| الخادم | `https://pointage-api-xxx.onrender.com` | Render |
| القاعدة | `neon.tech` | Neon |

---

## مشاكل شائعة وحلولها

### الخادم ما كيشغلش
- تأكد من `npm start` في Start Command
- تأكد من `DATABASE_URL` معرّف صحيح
- افتح لوجوات Render وشوف الأخطاء

### CORS Error
الكود مدعوم بـ `cors()` في `server/index.mjs`، ما غادرش تعديلو.

### الموقع يعمل محلياً وما كيشغل على السحابة
- تأكد من `VITE_API_URL` معرّف في Vercel Environment Variables
- أعد البناء (Redeploy) بعد إضافة المتغير

### الخاديم يدخل في وضع النوم (Sleep Mode)
في الخطة المجانية لـ Render، الخادم يدخل في وضع النوم بعد 15 دقيقة من عدم الاستخدام.
أول طلب بعد فترة قد يأخذ 30-60 ثانية بشان يصحى. الباقي كايمشي بسرعة!
