# 5-laboratoriya ishi: Code review amaliyoti GitHub'da. GitHub Actions bilan CI pipeline yaratish

## 1. Code Review qoidalari (AgroManage)
* Har bir `Pull Request` (`feature/*` -> `develop`) kod tekshiruvidan (code review) o‘tishi shart.
* Tekshiruvda kodning tushunarliligi, takrorlanuvchi qismlar yo‘qligi, `lands`, `crops`, `harvest`, `machinery` va `finance` modullarida kiritish qiymatlari tekshirilishi hamda izohlarning aniqligi baholanadi.
* Aniqlangan kamchiliklar tuzatilgach va tasdiq olgachgina branch `develop` ga qo‘shiladi (merge).

## 2. GitHub Actions bilan CI pipeline (`.github/workflows/ci.yml`)
* `develop` yoki `main` branchga `push` yuborilganda yoki `Pull Request` ochilganda avtomatik ishga tushadi.
* Kodni yuklab olish, ishchi muhitni sozlash, sintaksis/kod uslubini tekshirish va avtomatik testlarni ishga tushirish bosqichlaridan iborat.

| Bosqich | Vazifa | Kutiladigan natija |
| :--- | :--- | :--- |
| **1. Checkout** | Repozitoriya kodini runner muhitiga olish | Kod tayyorlanadi |
| **2. Setup** | Kerakli til/runtime va kutubxonalarni o‘rnatish | Muhit sozlanadi |
| **3. Lint / Check** | Kod uslubi va sintaksisini tekshirish | Uslub xatolari topiladi |
| **4. Test** | Modullar mantiqini avtomatik sinash | Merge xavfsizligi tasdiqlanadi |
