<div align="center">

# رفّ · Raff

**E-commerce store for Saudi handcrafts with a merchant dashboard**

[![Live app](https://img.shields.io/badge/Live%20app-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/projects/raff/) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `Vite` · `Figma`

<img src="docs/cover.webp" alt="Raff screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**متجر إلكتروني ولوحة تاجر** · 2026

متجر إلكتروني كامل يعمل في المتصفح بلا خادم: كتالوج 35 قطعة يدوية بفلاتر وبحث عربي ذكي، صفحة منتج يتلوّن رسمها مع اللون المختار، سلة تعيد التسعير من «الخادم» مع الضريبة والشحن المجاني، دفع بثلاث خطوات مع مدى و3-D Secure وApple Pay والتقسيط والدفع عند الاستلام، وحساب للعميل ولوحة تاجر للطلبات والمخزون والأكواد والعملاء، فيها لصق المنتجات من Excel ونسخ رسالة واتساب للطلب وطباعة بوليصة التجهيز. كل البيانات تمر عبر طبقة خدمات واحدة تتحول إلى خادم حقيقي بمتغير واحد.

**المشكلة:** الحرفيون والعلامات المحلية الصغيرة يبيعون عبر رسائل التواصل: صورة واحدة وسؤال «كم السعر؟» ثم محادثة طويلة لتأكيد اللون والعنوان وطريقة الدفع، ولا يعرف المشتري المبلغ النهائي مع الضريبة والشحن حتى النهاية.

**الحل:** متجر يعرض كل لون بصورته وسعره شاملاً الضريبة، وسلة تحسب كل شيء من الخادم قبل الدفع، ودفع قصير بطرق الدفع التي يستخدمها السعوديون فعلاً، ولوحة تاجر تعرض ما ينتظر قراره اليوم.

### أبرز المزايا

- بحث عربي يتجاهل الهمزات والتاء المربوطة واقتراحات فورية
- فلاتر بالحرفة والسعر واللون والتوفر يحفظها الرابط
- سلة بتسعير من الخادم: ضريبة 15% وشحن مجاني فوق 300 ر.س وأكواد خصم
- محاكاة دفع بمدى وبطاقات مع 3-D Secure وApple Pay والتقسيط والدفع عند الاستلام
- العنوان الوطني والجوال السعودي وتاريخ هجري في الطلب
- لوحة تاجر: مبيعات ومخزون وأكواد، لصق من Excel، رسالة واتساب وبوليصة تجهيز، وتصدير CSV
- عربي/إنجليزي، فاتح/داكن، وجوال أولاً

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5184/projects/raff/
npm run build      # type-check, build and prerender to dist/
```

Runs fully in the browser on a built-in mock server, so no backend is needed. `core/` holds the shared plumbing (service layer, auth, i18n, theme, router, formatters) used by all my portfolio apps.

## Technical notes

A handmade Saudi crafts store with a merchant dashboard — frontend-only, deployed at
`https://abdulhadi.review/projects/raff/`. Arabic (RTL) by default with English, light/dark, mobile-first
with a bottom tab bar on phones. The dashboard covers orders (CSV export, printable packing slip, copyable
WhatsApp message), products (including adding drafts from pasted spreadsheet rows), coupons and customers.

Demo accounts: use the one-click buttons on the sign-in page (credentials live in `src/mock/seed.ts`).
Test card: `4111 1111 1111 1111`, any future expiry, 3-D Secure code `1234`.
Payments are simulated (cards, 3-D Secure, Apple Pay, instalments): nothing is charged, and no shipping
carrier or SMS/OTP service is contacted.

## Structure

```
src/
  api/          types.ts (wire shapes) · services.ts (the only place with endpoint paths)
  mock/         server.ts (routes + business rules) · seed.ts · data/*.json · none.ts (real-API builds)
  state/        cart · session · wishlist · quote
  components/   Header, BottomNav, CartDrawer, ProductCard, ProductArt (SVG product illustrations), ui atoms
  pages/        Home, Shop, Product, Checkout, Order, Track, Auth, Account, admin/*
  i18n/         ar.ts · en.ts
  styles/       tokens.css · base.css
  entry-server.tsx + scripts/prerender.mjs   build-time prerender of the first screen
docs/           api-contract.md · database-schema.md · architecture.md · lighthouse.json
```

## Switching to the real backend

```bash
# .env.local
VITE_USE_MOCK=false
VITE_API_URL=https://api.example.com/api/v1
```

Then follow `docs/architecture.md → Moving from mock to real` (hosted card fields, 3-D Secure redirect, CSP `connect-src`).

---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
