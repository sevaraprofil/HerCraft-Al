# HerCraft AI — sayt (demo versiya)

Bu to‘liq **statik** sayt: `index.html` + `assets/` papkasi. Server yoki build kerak emas.

## Vercel'ga joylash

### 1-usul: GitHub orqali (tavsiya etiladi; har o‘zgarish avtomatik yangilanadi)
1. github.com'da yangi repozitoriy oching (masalan `hercraft-ai`) va shu papkadagi hamma fayllarni yuklang (`Add file → Upload files`).
2. vercel.com → **Add New… → Project** → GitHub repozitoriyingizni tanlang → **Import**.
3. Sozlamalar: **Framework Preset = Other**; Build Command, Output Directory va Install Command — bo‘sh qoldiring.
4. **Deploy** tugmasi. 30 soniyada `https://<loyiha>.vercel.app` manzili tayyor bo‘ladi.

### 2-usul: Vercel CLI (kompyuteringizdan)
```
npm i -g vercel
cd hercraft-ai-site
vercel          # birinchi marta: hisobingizga kiring, savollarga Enter bosing
vercel --prod   # asosiy manzilga chiqarish
```

## O‘zgartirish
- Matn va dizayn `index.html` ichida. Yangi Tailwind klasslari qo‘shsangiz, CSS'ni qayta kompilyatsiya qiling: `npm install` va `npm run css`.
- Logotip: `assets/logo.png`, brauzer belgisi: `assets/emblem.png`.
- Mahsulot suratlari Wikimedia Commons'dan to‘g‘ridan-to‘g‘ri ulangan. Barqarorroq bo‘lishi uchun ularni yuklab `assets/photos/` ichiga qo‘yib, `index.html` dagi `IMG(...)` funksiyasini shu fayllarga yo‘naltirish mumkin (litsenziya shartlariga rioya qiling).

## Eslatma
Moliyaviy raqamlar loyiha modeliga asoslangan reja (demo) ko‘rsatkichlari; buyurtmalar va hunarmand ismlari namunaviy.
