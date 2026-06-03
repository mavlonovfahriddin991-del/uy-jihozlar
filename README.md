# 🤖 Uy Jihozlari Telegram Boti

Ushbu loyiha uyingiz uchun kerakli maishiy jihozlarni tanlash va buyurtma berishga mo'ljallangan juda interaktiv, zamonaviy Telegram botdir. Unda aqlli savol-javob (tavsiya) tizimi, mahsulotlar katalogi, savatcha va buyurtmani rasmiylashtirish tizimi mavjud.

## 🚀 Ishga Tushirish Bosqichlari

Botni ishga tushirish uchun quyidagi oddiy amallarni bajaring:

### 1-bosqich: Telegram Bot Token olish
1. Telegramda [@BotFather](https://t.me/BotFather) botini qidiring va kiring.
2. `/newbot` buyrug'ini yuboring.
3. Botingizga nom bering (masalan: `Uy jihozlari Humoyun`).
4. Botingizga username bering (oxiri `_bot` bilan tugashi kerak, masalan: `uy_jihozlari_humoyun_bot`).
5. **BotFather** sizga maxsus **API Token** beradi (masalan: `123456789:ABCdefGhIJKlmNoPQRsTUVwxyZ`).

### 2-bosqich: Sozlamalarni kiritish (.env)
Loyiha papkasidagi `.env` faylini VS Code yordamida oching va o'zgartiring:
* `BOT_TOKEN` qismiga BotFather bergan tokenni yozing.
* `ADMIN_CHAT_ID` qismiga o'zingizning Telegram ID raqamingizni yozing (bu buyurtmalar sizga yetib borishi uchun kerak). ID'ingizni bilish uchun Telegramda [@userinfobot](https://t.me/userinfobot) botiga kirib `/start` buyrug'ini yuboring, u sizga ID raqamingizni yuboradi.

Misol:
```env
BOT_TOKEN=123456789:ABCdefGhIJKlmNoPQRsTUVwxyZ
ADMIN_CHAT_ID=987654321
```

### 3-bosqich: Terminalda ishga tushirish
VS Code terminalini oching (yoki `Ctrl + ~` tugmalarini bosing) va quyidagi buyruqlarni yozing:

1. **Kutubxonalarni o'rnatish** (Agar hali o'rnatilmagan bo'lsa):
   ```bash
   npm.cmd install
   ```

2. **Botni ishga tushirish (Oddiy rejim)**:
   ```bash
   npm.cmd start
   ```

3. **Botni dasturchi rejimida ishga tushirish** (Kod o'zgarganda bot avtomatik o'zini o'zi qayta ishga tushiradi):
   ```bash
   npm.cmd run dev
   ```

---

## 🛠 Loyiha Tuzilishi (Fayllar vazifasi)

* `src/index.js` - Botning asosiy boshqaruv nuqtasi (buyruqlar, menyular).
* `src/database.js` - Jihozlar ro'yxati (muzlatgichlar, televizorlar, kir yuvish mashinalari), narxlari, ma'lumotlari va rasmlari.
* `src/keyboards.js` - Tugmalar va menyular to'plami.
* `src/scenes/surveyScene.js` - Aqlli tavsiya berish uchun foydalanuvchiga ketma-ket savollar berish sahnasi.
* `src/scenes/checkoutScene.js` - Buyurtma berishda mijoz ma'lumotlarini to'plash (ism, telefon, manzil) sahnasi.
* `assets/images/` - Jihozlarning 8K o'lchamdagi ajoyib ko'rinishdagi rasmlari.

## 🌟 Botning afzalliklari:
1. **Aqlli so'rovnoma:** Foydalanuvchiga keraksiz savollar bermaydi. Masalan, "Oshxona" tanlansa, faqat muzlatgich yoki mikrotolqinli pech taklif etiladi.
2. **Narx toifalari:** Ekonom, O'rta yoki Premium toifadagi jihozlarni o'z byudjetiga moslab tanlash imkoniyati.
3. **Savatcha tizimi:** Bir vaqtning o'zida bir nechta mahsulotni savatga qo'shish va ularni miqdori bo'yicha hisoblash.
4. **Admin Panel bilan integratsiya:** Buyurtma berilgan zahoti barcha ma'lumotlar avtomatik tarzda Admin (siz) chatiga yetib boradi.
