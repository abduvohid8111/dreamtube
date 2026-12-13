# 🎬 Dream YouTube

YouTube'dan ilhomlangan veb-ilova. Videolarni qidirish va tomosha qilish uchun qulay, tez va zamonaviy interfeys.

🔗 **Demo:** [https://dream-youtube.netlify.app](https://dream-youtube.netlify.app)

> ⚠️ Quyidagi `[...]` bilan belgilangan joylarni o'z loyihangizga qarab to'ldiring.

---

## 📌 Loyiha haqida

**Dream YouTube** — [loyiha maqsadini 1-2 gapda yozing, masalan: "YouTube videolarini qidirish va ko'rish imkonini beruvchi veb-ilova"].

## ✨ Imkoniyatlar

- [Videolarni qidirish]
- [Video ijro etish sahifasi]
- [Kategoriyalar / tavsiya etilgan videolar]
- [Kanal sahifasi]
- [Mobil va kompyuter uchun moslashuvchan (responsive) dizayn]

## 🛠 Texnologiyalar

- [Frontend: React / Vue / HTML, CSS, JavaScript]
- [Stil: Tailwind CSS / Material UI / CSS]
- [API: YouTube Data API v3 / RapidAPI]
- Hosting: [Netlify](https://www.netlify.com/)

## 🚀 Lokal ishga tushirish

1. Repozitoriyani klonlang:

   ```bash
   git clone https://github.com/[username]/[repo-name].git
   cd [repo-name]
   ```

2. Kerakli paketlarni o'rnating:

   ```bash
   npm install
   ```

3. Loyiha ildizida `.env` fayl yarating va API kalitingizni kiriting:

   ```env
   [VITE_API_KEY=sizning_api_kalitingiz]
   ```

4. Loyihani ishga tushiring:

   ```bash
   npm run dev
   ```

   Brauzerda `http://localhost:[port]` manzilini oching.

## 📦 Build qilish

```bash
npm run build
```

Tayyor fayllar `[dist / build]` papkasida paydo bo'ladi.

## ☁️ Netlify'ga deploy qilish

1. Loyihani GitHub'ga yuklang.
2. [Netlify](https://app.netlify.com/) da **Add new site → Import an existing project** ni tanlang.
3. GitHub repozitoriyangizni ulang.
4. Sozlamalar:
   - **Build command:** `[npm run build]`
   - **Publish directory:** `[dist / build]`
5. `.env` dagi o'zgaruvchilarni **Site settings → Environment variables** bo'limiga qo'shing.
6. **Deploy site** tugmasini bosing.

## 📸 Skrinshotlar

<!-- Skrinshotlarni screenshots/ papkasiga qo'yib, shu yerga qo'shing: -->
<!-- ![Bosh sahifa](screenshots/home.png) -->

## 🤝 Hissa qo'shish

Takliflar va xatolar haqida xabar berish uchun **Issues** bo'limidan foydalaning yoki **Pull Request** yuboring.

## 👤 Muallif

- GitHub: [@[username]](https://github.com/[username])

## 📄 Litsenziya

Bu loyiha [MIT](LICENSE) litsenziyasi ostida tarqatiladi.
