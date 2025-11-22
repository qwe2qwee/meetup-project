# Meetup App

تطبيق ويب لإدارة وعرض اللقاءات (Meetups) مبني باستخدام Next.js و MongoDB.

## نظرة عامة

يتيح هذا التطبيق للمستخدمين:
- استعراض قائمة اللقاءات المتاحة
- عرض تفاصيل كل لقاء
- إضافة لقاءات جديدة

## التقنيات المستخدمة

| التقنية | الإصدار | الوصف |
|---------|---------|-------|
| Next.js | 13.5.6 | إطار عمل React للـ Full-stack |
| React | 18.x | مكتبة بناء واجهات المستخدم |
| MongoDB | 6.2.0 | قاعدة بيانات NoSQL |

## هيكل المشروع

```
meetup-project/
├── components/
│   ├── layout/
│   │   ├── Layout.js          # التخطيط الرئيسي
│   │   └── MainNavigation.js  # شريط التنقل
│   ├── meetups/
│   │   ├── MeetupD.js         # عرض تفاصيل اللقاء
│   │   ├── MeetupItem.js      # عنصر لقاء واحد
│   │   ├── MeetupList.js      # قائمة اللقاءات
│   │   └── NewMeetupForm.js   # نموذج إضافة لقاء
│   └── ui/
│       └── Card.js            # مكون البطاقة
├── pages/
│   ├── api/
│   │   ├── meetups.js         # API جلب اللقاءات
│   │   └── new-meetup.js      # API إضافة لقاء
│   ├── [meetupId]/
│   │   └── index.js           # صفحة تفاصيل اللقاء
│   ├── new-meetup/
│   │   └── index.js           # صفحة إضافة لقاء جديد
│   ├── _app.js                # مكون التطبيق الرئيسي
│   └── index.js               # الصفحة الرئيسية
├── public/                    # الملفات الثابتة
└── styles/                    # ملفات التنسيق
```

## الصفحات

| المسار | الوصف |
|--------|-------|
| `/` | الصفحة الرئيسية - عرض جميع اللقاءات |
| `/new-meetup` | نموذج إضافة لقاء جديد |
| `/[meetupId]` | عرض تفاصيل لقاء محدد |

## API Endpoints

| المسار | الطريقة | الوصف |
|--------|---------|-------|
| `/api/new-meetup` | POST | إضافة لقاء جديد |
| `/api/meetups` | GET | جلب جميع اللقاءات |

## التثبيت والتشغيل

### 1. استنساخ المشروع

```bash
git clone <repository-url>
cd meetup-project
```

### 2. تثبيت الاعتماديات

```bash
npm install
```

### 3. إعداد قاعدة البيانات

تأكد من إعداد اتصال MongoDB Atlas أو قاعدة بيانات MongoDB محلية.

### 4. تشغيل خادم التطوير

```bash
npm run dev
```

افتح المتصفح على [http://localhost:3000](http://localhost:3000)

## الأوامر المتاحة

| الأمر | الوصف |
|-------|-------|
| `npm run dev` | تشغيل خادم التطوير |
| `npm run build` | بناء التطبيق للإنتاج |
| `npm run start` | تشغيل خادم الإنتاج |
| `npm run lint` | فحص جودة الكود |

## الميزات التقنية

- **Static Site Generation (SSG)**: توليد الصفحات بشكل ثابت لأداء أفضل
- **Incremental Static Regeneration (ISR)**: تحديث الصفحات تلقائياً كل ثانية
- **Dynamic Routes**: مسارات ديناميكية لصفحات تفاصيل اللقاءات
- **API Routes**: نقاط نهاية API مدمجة في Next.js

## نموذج بيانات اللقاء

```javascript
{
  title: String,       // عنوان اللقاء
  image: String,       // رابط صورة اللقاء
  address: String,     // عنوان الموقع
  description: String  // وصف اللقاء
}
```

## النشر

يمكن نشر التطبيق بسهولة على:
- [Vercel](https://vercel.com) (موصى به لتطبيقات Next.js)
- [Netlify](https://netlify.com)
- أي خادم يدعم Node.js

```bash
npm run build
npm run start
```

## المساهمة

المساهمات مرحب بها! يرجى فتح Issue أو Pull Request.

## الترخيص

هذا المشروع مفتوح المصدر.
