# DGA
# 🎨 نظام التصميم - Design System

## 📁 محتويات المشروع

```
project/
├── ramy_token.css      # متغيرات التصميم (Design Tokens)
├── components.css      # المكونات القابلة لإعادة الاستخدام
├── demo.css           # تنسيقات صفحة العرض
└── index.html         # صفحة العرض التجريبي
```

---

## 🚀 كيفية الاستخدام

### 1️⃣ إضافة المكون في صفحتك

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="ramy_token.css">
  <link rel="stylesheet" href="components.css">
</head>
<body>
  
  <!-- استخدم المكون -->
  <div class="feature-card">
    <div class="feature-card__icon-wrapper">
      <!-- ضع الأيقونة هنا -->
      <svg class="feature-card__icon" viewBox="0 0 24 24">
        <!-- SVG path -->
      </svg>
    </div>
    
    <h3 class="feature-card__title">عنوان المكون</h3>
    
    <button class="feature-card__arrow">
      <!-- أيقونة السهم -->
    </button>
  </div>

</body>
</html>
```

---

## 🎨 المكونات المتوفرة

### ✅ Feature Cards (بطاقات المميزات)

```html
<div class="feature-card">
  <div class="feature-card__icon-wrapper">
    <svg class="feature-card__icon">...</svg>
  </div>
  <h3 class="feature-card__title">العنوان</h3>
  <button class="feature-card__arrow">→</button>
</div>
```

**تغيير لون الأيقونة:**
```html
<!-- أخضر (افتراضي) -->
<div class="feature-card__icon-wrapper">

<!-- بنفسجي -->
<div class="feature-card__icon-wrapper feature-card__icon-wrapper--lavender">

<!-- ذهبي -->
<div class="feature-card__icon-wrapper feature-card__icon-wrapper--gold">
```

---

### ✅ Buttons (الأزرار)

```html
<!-- زر أساسي -->
<button class="btn btn-primary">اضغط هنا</button>

<!-- زر ثانوي -->
<button class="btn btn-secondary">زر ثانوي</button>

<!-- زر محدد -->
<button class="btn btn-outline">محدد</button>

<!-- زر شفاف -->
<button class="btn btn-ghost">شفاف</button>
```

---

### ✅ Info Cards (بطاقات المعلومات)

```html
<div class="info-card">
  <div class="info-card__header">
    <span class="info-card__badge">جديد</span>
  </div>
  <h3 class="info-card__title">عنوان البطاقة</h3>
  <p class="info-card__description">الوصف...</p>
  <div class="info-card__footer">
    <span class="info-card__date">منذ يومين</span>
    <a href="#" class="info-card__link">اقرأ المزيد</a>
  </div>
</div>
```

**أنواع الشارات:**
```html
<span class="info-card__badge">جديد</span> <!-- أخضر -->
<span class="info-card__badge info-card__badge--warning">مهم</span> <!-- أصفر -->
<span class="info-card__badge info-card__badge--error">عاجل</span> <!-- أحمر -->
```

---

## 🎯 إضافة مكون جديد

عندما تريد إضافة مكون جديد، اتبع هذه الخطوات:

### 1. استخدم Design Tokens الموجودة

```css
.my-new-component {
  /* الألوان */
  background: var(--sa-600);
  color: var(--white);
  border: 1px solid var(--gray-200);
  
  /* المسافات */
  padding: var(--spacing-lg);
  margin-bottom: var(--spacing-xl);
  gap: var(--spacing-md);
  
  /* الخطوط */
  font-family: var(--font-sans);
  font-size: var(--fs-text-lg);
  line-height: var(--lh-text-lg);
  font-weight: var(--font-weight-heading);
  
  /* الزوايا */
  border-radius: var(--radius-lg);
  
  /* الظلال */
  box-shadow: var(--shadow-md);
}
```

### 2. احفظ المكون في `components.css`

```css
/* ====================================
   My New Component - مكوني الجديد
   ==================================== */

.my-component {
  /* الأنماط هنا */
}

.my-component__element {
  /* عنصر فرعي */
}

.my-component--variant {
  /* نوع مختلف */
}
```

### 3. استخدمه في HTML

```html
<div class="my-component">
  <h3 class="my-component__element">المحتوى</h3>
</div>
```

---

## 🎨 الألوان المتوفرة

### الألوان الأساسية
- `--sa-600` (الأخضر الأساسي)
- `--lavender-500` (البنفسجي)
- `--gold-600` (الذهبي)

### الألوان الدلالية
- `--success-500` (نجاح)
- `--error-500` (خطأ)
- `--warning-500` (تحذير)
- `--info-500` (معلومات)

### الألوان المحايدة
- `--gray-900` إلى `--gray-50`
- `--white` و `--black`

---

## 📏 المسافات

استخدم المتغيرات الجاهزة:

```css
padding: var(--spacing-xs);   /* 4px */
padding: var(--spacing-sm);   /* 8px */
padding: var(--spacing-md);   /* 12px */
padding: var(--spacing-lg);   /* 16px */
padding: var(--spacing-xl);   /* 20px */
padding: var(--spacing-2xl);  /* 24px */
padding: var(--spacing-3xl);  /* 32px */
/* ... حتى 11xl */
```

---

## 📱 Responsive Design

جميع المكونات متجاوبة تلقائياً:

- **Desktop:** > 1280px
- **Tablet:** 768px - 1279px
- **Mobile:** < 768px

```css
/* مثال */
@media (max-width: 767px) {
  .my-component {
    padding: var(--spacing-md);
  }
}
```

---

## 🔄 تخصيص المكونات

### تغيير الألوان الأساسية

في `ramy_token.css`:

```css
:root {
  --sa-600: #1b8354; /* غيّر هذا اللون */
}
```

### تغيير الخطوط

```css
:root {
  --font-sans: "Cairo", "IBM Plex Sans Arabic";
}
```

---

## ✅ أفضل الممارسات

1. **استخدم Design Tokens دائماً** - لا تكتب قيم ثابتة
2. **اتبع نمط BEM** للتسمية: `.block__element--modifier`
3. **اجعل المكونات قابلة لإعادة الاستخدام**
4. **اختبر على جميع الأجهزة**
5. **أضف تعليقات واضحة**

---

## 📚 مصادر الأيقونات

- [Heroicons](https://heroicons.com/)
- [Lucide Icons](https://lucide.dev/)
- [Phosphor Icons](https://phosphoricons.com/)

---

## 🎯 مثال عملي كامل

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="ramy_token.css">
  <link rel="stylesheet" href="components.css">
  <title>مشروعي</title>
</head>
<body>
  
  <div class="container">
    <section class="mb-lg">
      <h1>مرحباً بك</h1>
      
      <div class="cards-grid">
        <div class="feature-card">
          <!-- المحتوى -->
        </div>
      </div>
      
      <button class="btn btn-primary">ابدأ الآن</button>
    </section>
  </div>

</body>
</html>
```

---

## 💡 نصائح

- **للمشاريع الكبيرة:** قسّم `components.css` إلى ملفات أصغر
- **للأداء:** استخدم CSS Minifier قبل النشر
- **للصيانة:** وثّق كل مكون جديد في هذا الملف

---

✨ **الآن أنت جاهز لبناء أي مكون تريده باستخدام نظام التصميم الموحّد!**
