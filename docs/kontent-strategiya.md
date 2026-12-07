# Sharpa Reels: nega 100 ta ko'rish va qanday qilib 400 000+ ga chiqish

Ma'lumot: Buffer, @sharpa_robot, oxirgi 40 ta reel (2026-11-19 — 2026-12-07).

## 1. Raqamlar nima deydi

| Natija | Reel | Ko'rish | Ulashish | Saqlash |
|---|---|---|---|---|
| Eng yaxshi | `reklama.mp4` «Tunda mijoz yozdi — siz uxlayotgan edingiz…» | **4 331** | 15 | 17 |
| 2-o'rin | `hack-018` «Bepul Wi-Fi'da buni hech qachon qilmang!» | **1 244** | 6 | 7 |
| Odatiy (30+ ta reel) | «Uchta fakt / uchta hiyla» shabloni | **100–170** | 0 | 0–1 |
| Deyarli nol | `reklama-001…004`, `serial2`, `fakt-016` | **0–3** (reach = 1) | 0 | 0 |

Xulosa:
- **100–150 — bu Instagram'ning birinchi sinov guruhi.** Reel ularda ulashish/saqlash olmagani uchun keyingi (kattaroq) auditoriyaga chiqarilmayapti. Muammo ko'rsatish emas, **ulashish va saqlash yo'qligi**.
- **Ishlagan ikkalasida umumiy narsa:** aniq og'riq yoki xavf ("siz uxlayotganda mijoz ketdi", "Wi-Fi'da buni qilmang"), birinchi jumlada tomoshabinning o'zi haqida gap. Ular 6–15 marta ulashilgan.
- **«Uchta fakt» shabloni ishlamayapti:** sarlavha nima ekanini aytmaydi (qiziqish yo'q), hammasi bir xil ko'rinadi, ulashishga sabab yo'q.
- **0–3 ko'rish (reach = 1)** — Instagram umuman tarqatmagan. To'g'ridan-to'g'ri reklama (Sharpa/bot chaqiruvi) va bir xil videoning qayta yuklanishi shunday cheklanadi. Reklamani alohida post qilmang: foydali video ichida oxirida 2 soniya eslatish yetadi.

## 2. Kontent arxitekturasi (3 ustun)

| Ustun | Ulushi | Maqsad | Misol hook |
|---|---|---|---|
| **Xavf / ogohlantirish** (xavfsizlik, firibgarlik, telefon) | 40% | ulashish ("buni onamga yuboraman") | «Bu SMS kelsa — hech narsa bosmang» |
| **Og'riq + yechim** (Telegram, biznes, vaqt) | 40% | saqlash | «Mijoz yozdi, siz uxladingiz — ertalab u raqobatchida» |
| **Hayratlanarli fakt** (O'zbekiston, tarix) | 20% | izoh/bahs | «Toshkent metrosi bitta sabab bilan zilziladan omon qolgan» |

Sharpa faqat yechim sifatida, videoning oxirgi 2–3 soniyasida.

## 3. Har bir reel uchun qoidalar

1. **Birinchi 1 soniya:** sarlavha = aniq va'da yoki xavf, «uchta fakt» emas. Formulalar: `.claude/skills/viral-hooks/hooks-database.md`.
2. **Uzunlik 12–20 s** (hozir 31–38 s). Qisqa reel oxirigacha ko'riladi va qayta aylanadi — bu eng kuchli signal.
3. **Bitta video — bitta g'oya.** Uchta faktni uchta alohida reelga bo'ling: kontent 3 barobar ko'payadi.
4. **Ulashish sababi:** oxirida «Buni bilishi kerak bo'lgan odamga yuboring» (engagement bait emas — aniq sabab bilan).
5. **Izoh:** birinchi qator hookni takrorlaydi, 3–5 ta aniq hashtag (hozir 9–10 ta umumiy).
6. **Birinchi 30–60 daqiqa:** har bir izohga javob bering; reelni Stories'ga ulashing.
7. **Original ovoz:** o'zbekcha jonli ovoz (TTS emas) ishonchni oshiradi.

## 4. 400 000 — 1 000 000 ko'rish haqida rost gap

Bitta reelning 400 000+ ko'rishi faqat u Explore/Reels tasmasiga chiqqanda bo'ladi, buning uchun 1 000 ko'rishga ~15–30 ta ulashish kerak. Hozir bizda ~0. Kafolat yo'q, lekin yo'l bor:
- 2 hafta davomida kuniga 2 ta yangi formatdagi reel; har haftada eng ko'p **ulashilgan** 2 tasining formatini takrorlash, qolganini tashlash.
- `reklama.mp4` va `hack-018` formatida 10 ta variant (boshqa og'riq/xavf bilan).
- Muvaffaqiyat o'lchovi: ko'rish emas, **ulashish / reach** (maqsad > 1%). Shunga yetganda reel o'z-o'zidan 10 000+ ga chiqadi.

## 5. Skill'lardan foydalanish

Claude'ga ayting: «`ig-content-planner` bilan keyingi 2 haftalik reja», «`viral-hooks` bilan shu mavzuga 10 ta hook», «`ig-caption-writer` bilan izoh». Skill'lar: `.claude/skills/README.md`.
