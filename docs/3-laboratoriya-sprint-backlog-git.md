# 3-laboratoriya ishi: Jira'da sprint va backlog sozlash. Git branch va Pull Request amaliyoti

## 1. Product Backlog va Sprint Backlog
* **Product Backlog:** `US-01` dan `US-05` gacha bo‘lgan barcha vazifalar ustuvorlik tartibida joylashtiriladi (`lands` va `crops` modullari birinchi navbatda).
* **1-Sprint (2 hafta):** `US-01` (3 SP), `US-02` (5 SP) va `US-03` (5 SP) vazifalari olinadi (`To Do` -> `In Progress` -> `Done`).
* **Keyingi bosqichlar:** `US-04` (`machinery`) va `US-05` (`finance`) keyingi sprint rejasiga kiritiladi.

## 2. Git branch va Pull Request (PR) tartibi
* Asosiy kodlar `main` va `develop` branchlarida yuritiladi.
* Har bir yangi vazifa `develop` branchidan alohida `feature/...` branchida ishlab chiqiladi.
* Ish tayyor bo‘lgach, `feature/...` dan `develop` branchga **Pull Request** ochiladi, ko‘rib chiqiladi va tasdiqlangach birlashtiriladi (merge).

| Vazifa | Jira holati | Ishchi branch | Maqsad branch |
| :--- | :--- | :--- | :--- |
| **US-01 (`lands`)** | `Done` | `feature/lands` | `develop` |
| **US-02 (`crops`)** | `In Progress` | `feature/crops` | `develop` |
| **US-03 (`harvest`)** | `To Do` | `feature/harvest` | `develop` |
| **US-04 (`machinery`)** | `Backlog` | `feature/machinery` | `develop` |
| **US-05 (`finance`)** | `Backlog` | `feature/finance` | `develop` |
