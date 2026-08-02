# 🏥 عيادة الدكتور أحمد سالم - نظام المواعيد

> **نظام حجز مواعيد طبية متكامل** - من العيادة للمريض

## 📋 عن المشروع

نظام **Full-Stack** متكامل لعيادة الدكتور أحمد سالم (أخصائي باطنة وجهاز هضمي) في مصر الجديدة. النظام بيغطي حجز المواعيد، ملفات المرضى، الروشتات، والتقارير الطبية.

### العنوان
📍 ١٢ شارع العروبة، مصر الجديدة، القاهرة  
📞 ٠٢٢٤١٥٦٧٨٩ | 📱 ٠١١٢٣٤٥٦٧٨٩

## 🚀 التقنيات

### Frontend
- ⚛️ **Next.js 14** (App Router)
- 🔷 **TypeScript**
- 🎨 **Tailwind CSS** + shadcn/ui
- 📅 **React Big Calendar** للمواعيد
- 🔔 **Sonner** للتنبيهات
- 🛡️ **NextAuth.js** للمصادقة

### Backend
- 🟢 **Next.js API Routes**
- 🐘 **PostgreSQL**
- 📊 **Prisma ORM**
- 🔐 **NextAuth.js**
- 📧 **Nodemailer** (للتذكيرات)
- 🧪 **Jest** + **React Testing Library**

## 📁 هيكل المشروع

```
dr-salem-clinic/
├── prisma/
│   ├── schema.prisma       # قاعدة البيانات
│   └── seed.ts             # بيانات أولية
├── src/
│   ├── app/                # Next.js App Router
│   │   ├── (dashboard)/    # مجموعة الصفحات
│   │   │   ├── page.tsx    # الرئيسية
│   │   │   ├── appointments/
│   │   │   ├── patients/
│   │   │   ├── prescriptions/
│   │   │   └── reports/
│   │   ├── api/            # API Routes
│   │   └── auth/           # NextAuth
│   ├── components/         # مكونات reusable
│   ├── lib/                # Utilities
│   └── types/              # TypeScript types
├── public/
└── package.json
```

## ⚡ التشغيل السريع

### 1. التثبيت
```bash
npm install
```

### 2. قاعدة البيانات
```bash
npx prisma migrate dev --name init
npx prisma db seed
```

### 3. التشغيل
```bash
npm run dev
```

### 4. Environment Variables
```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/dr_salem?schema=public"

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key-here

# Email (for reminders)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

## 🔥 المميزات

- ✅ **حجز مواعيد أونلاين** - مع تقويم تفاعلي
- ✅ **ملفات المرضى** - تاريخ طبي كامل
- ✅ **روشتات رقمية** - مع طباعة PDF
- ✅ **تذكيرات تلقائية** - إيميل وواتساب
- ✅ **لوحة تحكم** - إحصائيات ورسوم بيانية
- ✅ **تقييمات** - تقييم الخدمة من المرضى
- ✅ **Auth** - تسجيل دخول آمن
- ✅ **Responsive** - يشتغل على كل الأجهزة

## 🛣️ API Endpoints

```
GET    /api/appointments          # كل المواعيد
POST   /api/appointments          # حجز موعد
PUT    /api/appointments/:id      # تعديل موعد
DELETE /api/appointments/:id      # إلغاء موعد
GET    /api/patients              # المرضى
POST   /api/patients              # مريض جديد
GET    /api/prescriptions         # الروشتات
POST   /api/prescriptions         # روشتة جديدة
GET    /api/reports/daily         # تقرير يومي
GET    /api/reports/monthly       # تقرير شهري
```

## 🧪 الاختبارات

```bash
npm test
```

## 📝 ملاحظات المطور

- الـ TypeScript فيه `any` في حتتين عشان مستعجل - هصلحهم
- الـ responsive شغال ٩٠٪ - لسه فيه حاجات صغيرة على الموبايل
- محتاج أضيف **PWA** عشان يشتغل offline
- الـ deployment على **Vercel** بس لسه مش متصل بالدومين

## 👤 المطور

**إسلام عامر** - Full Stack Developer  
📧 eslamamermohammed@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/eslam-amer-7a3978426) | [GitHub](https://github.com/eslamamermohamedamer-prog)

---
**Built with 💊, ☕ and a lot of async/await**