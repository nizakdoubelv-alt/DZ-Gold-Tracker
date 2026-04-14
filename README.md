# 🥇 لوحة أسعار الذهب الحية — السوق الجزائري

> **Live Gold Price Dashboard** — Real-time gold prices for the Algerian market built with zero dependencies.

![License](https://img.shields.io/badge/license-MIT-green)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5)
![Tailwind](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss)
![Vanilla JS](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript)

---

## 📸 مميزات المشروع

| الميزة | الوصف |
|---|---|
| ⏰ ساعة حية | توقيت الجزائر يتحدث كل ثانية |
| 📊 أسعار لحظية | تحديث تلقائي كل 60 ثانية |
| 🇩🇿 مرجع السوق | الإيطالي 18 قيراط كسعر مرجعي |
| 📈 مؤشرات الاتجاه | ▲/▼ مع قيمة التغير بالغرام |
| 🔍 شفافية كاملة | عرض السعر الخام + المصنعية لكل نوع |
| 🧮 حاسبة الشراء | احسب سعر أي قطعة بالوزن والنوع |
| 📉 رسم بياني | TradingView مباشر لـ XAU/USD |
| 📱 متجاوب | يعمل على الهاتف والحاسوب |
| ⚡ بدون اعتماديات | ملف HTML واحد فقط |

## 🚀 التشغيل السريع

### فتح مباشر
```
افتح index.html في أي متصفح
```

### خادم محلي
```bash
npm install
npm run dev
# http://localhost:5500
```

### أو عبر VS Code
1. ثبّت إضافة **Live Server**
2. افتح `index.html` → انقر بزر الماوس الأيمن → **Open with Live Server**

## 🔧 الإعدادات

افتح `src/index.html` وعدّل المتغيرات في أعلى `<script>`:

```javascript
const API_URL = 'https://api.gold-api.com/price/XAU';
const dollarExchangeRate = 234;     // سعر الصرف بالسوق الموازية
const margins = {
    k24: 500,    k24 bullion margin
    it18: 1800,  // Italian 18k making charge
    us18: 2000,  // American 18k making charge
    dz705: 1800, // Algerian 705 making charge
    casse: -1300 // Scrap melting deduction
};
```

## 📐 الصيغ الحسابية

```
raw24k  = (price / 31.1035) × dollarExchangeRate
raw18k  = raw24k × 0.75
raw705  = raw24k × 0.705

final   = raw + margin
```

## 📁 بنية المشروع

```
gold-dz/
├── src/
│   └── index.html          ← التطبيق الرئيسي
├── package.json            ← Scripts
├── .prettierrc             ← تنسيق الكود
├── .gitignore              ← Git exclusions
├── LICENSE                 ← MIT License
└── README.md               ← هذا الملف
```

## 🌐 مصادر البيانات

- **الأسعار**: [gold-api.com](https://api.gold-api.com/price/XAU) — مجاني بدون مفتاح
- **الرسم البياني**: [TradingView](https://www.tradingview.com)

## 📝 الترخيص

[MIT](LICENSE) — حر في الاستخدام والتعديل والنشر.
