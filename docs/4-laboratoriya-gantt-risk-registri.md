# 4-laboratoriya ishi: Gantt diagrammasi qurish. Risk registrini tuzish

## 1. Gantt diagrammasi bosqichlari (AgroManage)
* **1-hafta (Tahlil va arxitektura):** loyiha talablarini aniqlash, modullar (`lands`, `crops`, `harvest`, `machinery`, `finance`) tuzilmasi va ma’lumotlar modelini belgilash.
* **2–3-haftalar (`lands` va `crops` modullari):** yer uchastkalarini boshqarish va ekinlar / agrotexnik ishlarni qayd etish funksiyalarini ishlab chiqish.
* **4–5-haftalar (`harvest`, `machinery`, `finance` modullari):** hosil/ombor, texnika/yoqilg‘i va moliyaviy hisob-kitob modullarini yaratish hamda o‘zaro bog‘lash.
* **6-hafta (Sinov va topshirish):** xatoliklarni tekshirish, hujjatlarni tartiblash va loyiha himoyasiga tayyorlash.

## 2. Risk registri

| ID | Risk tavsifi | Ehtimollik | Ta’sir | Oldini olish / Javob chorasi |
| :--- | :--- | :---: | :---: | :--- |
| **R-01** | Moliya (`finance`) hisob-kitobida xatolik | O‘rta | Yuqori | Formula va test holatlarini alohida tekshirish |
| **R-02** | Talablarning ish jarayonida o‘zgarishi | Yuqori | O‘rta | Vazifalarni kichik sprintlarga bo‘lib yuritish |
| **R-03** | `develop` branchda merge konflikt chiqishi | O‘rta | O‘rta | Kichik commitlar va tez-tez `develop` bilan yangilash |
| **R-04** | Ma’lumotlar kiritishda noto‘g‘ri format | Yuqori | Past | Formada validatsiya va ogohlantirish xabarlari qo‘yish |
