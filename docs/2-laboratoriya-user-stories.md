# 2-laboratoriya ishi: User story yozish va baholash (AgroManage)

## 1. User story’lar va qabul qilish mezonlari

* **US-01 (Yer maydonlari):** Fermer xo‘jaligi rahbari sifatida yer uchastkalarini (gektar, tuproq turi, joylashuvi) qo‘shish va tahrirlashni xohlayman, toki xo‘jalikdagi barcha yerlar haqida aniq ma’lumotga ega bo‘lay.
  * *Mezonlar:* maydon, tuproq turi va nomi kiritiladi; ma’lumot saqlanadi va ro‘yxatda ko‘rinadi; manfiy yoki bo‘sh qiymatlarda ogohlantirish chiqadi.
* **US-02 (Ekinlar va agrotexnika):** Agronom sifatida yer maydoniga ekin turini biriktirish va bajarilgan agrotexnik ishlarni (ekish, sug‘orish, o‘g‘itlash) qayd etishni xohlayman, toki ishlar o‘z vaqtida bajarilishini nazorat qilinadi.
  * *Mezonlar:* maydon va ekin tanlanadi; sana va ish turi kiritiladi; bajarilgan ishlar tarixi saqlanadi.
* **US-03 (Hosil va ombor):** Omborchi sifatida yig‘ib olingan hosil hajmini va ombor qoldig‘ini kiritishni xohlayman, toki omborda qancha mahsulot borligini aniq bilaman.
  * *Mezonlar:* hosil qo‘shilganda qoldiq ortadi; chiqim qilinganda kamayadi; qoldiq manfiy bo‘lishiga yo‘l qo‘yilmaydi.
* **US-04 (Texnika va yoqilg‘i):** Mexanizator sifatida dalada ishlatilgan texnika va sarflangan yoqilg‘ini qayd etishni xohlayman, toki texnika va yoqilg‘i sarfi shaffof bo‘lsin.
  * *Mezonlar:* texnika, ish soati va sarflangan yoqilg‘i (litr) kiritiladi; tanlangan davr bo‘yicha umumiy sarf hisoblanadi.
* **US-05 (Moliya):** Buxgalter sifatida mavsumiy xarajat va daromadlarni toifasi bilan kiritishni xohlayman, toki xo‘jalikning foyda va xarajatlarini hisoblay olay.
  * *Mezonlar:* kirim va chiqim ajratiladi; jami xarajat, jami daromad va farq hisoblab chiqariladi.

## 2. Planning Poker va Story Point baholash

* **Shkala:** `1`, `2`, `3`, `5`, `8`, `13` (Fibonachchi qatori asosida).
* **Jarayon:** har bir user story va qabul qilish mezonlari o‘qiladi, ishtirokchilar ball tanlaydi, eng past va eng yuqori baholar muhokama qilinib, yakuniy story point kelishiladi.

| ID | User story | Story point | Qisqacha asos |
| :--- | :--- | :---: | :--- |
| **US-01** | Yer maydonlari (`lands`) | **3** | Oddiy kiritish/tahrirlash shakli va ro‘yxat |
| **US-02** | Ekinlar va agrotexnika (`crops`) | **5** | Maydon bilan bog‘liqlik va amallar tarixi |
| **US-03** | Hosil va ombor (`harvest`) | **5** | Ombor qoldig‘ini hisoblash va cheklov tekshiruvi |
| **US-04** | Texnika va yoqilg‘i (`machinery`) | **3** | Texnika, soat va yoqilg‘i sarfini qayd etish |
| **US-05** | Moliya (`finance`) | **8** | Toifalar, hisob-kitob va moliyaviy yakuniy ko‘rsatkichlar |
