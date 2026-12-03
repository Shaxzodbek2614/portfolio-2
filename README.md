# 🌐 Otabek — Shaxsiy Portfolio va Mini-Loyihalar Sayti

Ushbu repository Otabekning shaxsiy vizitka sayti hamda unga ulangan interaktiv loyihalardan (Viktorina, Mini-o‘yin va boshqalar) iborat ko‘p sahifali veb-platformadir.

---

## 📁 Loyiha tuzilmasi

```text
sayt/
├── index.html                   # 🏠 Asosiy bosh sahifa (Vizitka va loyihalar ko‘rgazmasi)
├── rasm.jpg                     # 👤 Bosh sahifa uchun profil fotosurati
├── README.md                    # 📖 Loyiha qo'llanmasi va asosiy qoidalar
│
├── viktarina/                   # 🐾 1-loyiha: Hayvonlar olami viktorinasi
│   └── index.html               # Viktorina sahifasi va logikasi
│
├── kichik-oyin/                 # 🍎 2-loyiha: Mevalarni tut o‘yini
│   └── index.html               # Canvas asosidagi mini-o‘yin sahifasi
│
└── mysite/                      # 🗂️ Zaxira vizitka papkasi
    ├── index.html
    └── rasm.jpg
```

---

## 📜 Asosiy qoidalar va talablar (Development Guidelines)

Loyihaga yangi sahifa yoki xususiyat qo‘shayotganda quyidagi qoidalarga qat’iy amal qilinishi lozim:

### 1. 🎨 Yagona dizayn va uslub (Design System)
Barcha sahifalar bir xil vizual uslubda bo‘lishi shart:
* **Shrift (Typography):**
  * Barcha sahifalarda yagona Google Font — **`Poppins`** (`wght@400;500;600;700;800`) ishlatiladi.
  * Zaxira shriftlar: `sans-serif`.
* **Asosiy ranglar palitrasi:**
  * **Fon gradienti:** `linear-gradient(135deg, #6a11cb 0%, #2575fc 50%, #00c9a7 100%)` (fixed attachment).
  * **Kartochkalar (Cards):** Sof oq fon (`#ffffff`), yumaloq burchaklar (`border-radius: 24px - 28px`), yumshoq soyalar (`box-shadow: 0 25px 60px rgba(0, 0, 0, 0.25)`).
  * **Asosiy tugmalar:** `linear-gradient(135deg, #6a11cb, #2575fc)`, oq matn, `border-radius: 999px` (hapdor shakl).
  * **Urg‘u (Accent) ranglar:** `#ff5e8a` (pushti), `#ff9a44` (to‘q sariq), `#00c9a7` (zangori-yashil).

---

### 2. 🧭 Navigatsiya qoidalari (Routing & Navigation)
* **Har bir loyiha sahifasida:**
  * Sahifaning chap yuqori qismida doimo **`← Bosh sahifaga`** tugmasi bo‘lishi shart (`../index.html` ga havola).
  * O‘yin yoki viktorina yakunlanganda (natija yoki Game Over ekranida) ham bosh sahifaga qaytish havolasi mavjud bo‘lishi kerak.
* **Bosh sahifada (`index.html`):**
  * Yangi yaratilgan har qanday loyiha **“🚀 Bizning loyihalarimiz”** bo‘limiga kartochka sifatida qo‘shiladi.
  * Kartochkada loyiha nomi, qisqacha tavsifi, ishlatilgan texnologiyalar teglari va to‘g‘ridan-to‘g‘ri havola ko‘rsatiladi.

---

### 3. 📱 Moslashuvchanlik (Responsiveness)
* Sayt har qanday ekranda — smartfon (320px+), planshet va noutbuk/desktoplarda birdek chiroyli va qulay ko‘rinishi kerak.
* HTML `<head>` qismida har doim:
  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  ```
* Interaktiv o‘yinlar mobil qurilmalarda **touch-action** (surish/barmoq bilan boshqarish) va kompyuterda klaviatura strelkalari bilan birdek boshqarilishi ta’minlanishi zarur.

---

### 4. ⚡ Kod tozaligi va mustaqilligi
* Har bir mini-loyiha o‘z papkasida joylashadi va tashqi og‘ir kutubxonalarsiz (Vanilla HTML, CSS, JavaScript) yengil va tez yuklanishi kerak.
* Nisbiy havolalar (relative paths) to‘g‘ri ko‘rsatilishi shart (masalan: `viktarina/index.html` yoki `../index.html`).

---

## 🚀 Ishga tushirish (Local Run)

Saytni o‘z kompyuteringizda yoki lokal serverda ochish juda oddiy:

1. Istalgan brauzerda bosh sahifani oching:
   - Faylni to‘g‘ridan-to‘g‘ri ochish: `sayt/index.html`
2. Yoki Python orqali lokal server ko‘tarish:
   ```bash
   # sayt papkasi ichida:
   python3 -m http.server 8000
   ```
   So‘ng brauzerda `http://localhost:8000` manziliga kiring.

