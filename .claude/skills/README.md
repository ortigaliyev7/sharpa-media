# Kontent skill'lari (Claude Code)

Bu papkadagi skill'lar Claude bilan Instagram Reels kontentini rejalashtirish, hook (birinchi 3 soniya), izoh va hashtag yozish uchun. Hammasi MIT litsenziyali ochiq manbadan olingan, o'zgartirilmagan:

| Skill | Manba | Nima uchun |
|---|---|---|
| `ig-content-planner`, `ig-hook-extractor`, `ig-caption-writer`, `ig-hashtag-strategist`, `ig-profile-optimizer`, `ig-repurposer`, `ig-carousel-planner`, `ig-humanizer`, `ig-audience-insights` | [sergebulaev/instagram-skills](https://github.com/sergebulaev/instagram-skills) (`LICENSE-instagram-skills`) | Instagram uchun reja, hook, izoh, hashtag, profil. Yordamchi kod: `.claude/lib`, `.claude/scripts`, qoidalar: `.claude/references` (masalan `algorithm-heuristics.md`) |
| `viral-hooks` | [rediumvex/viral-hooks-skill](https://github.com/rediumvex/viral-hooks-skill) | 100 ta viral hook formulasi (`hooks-database.md`) |
| `content-strategy`, `social`, `marketing-psychology` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`LICENSE-marketingskills`) | Kontent arxitekturasi (ustunlar, mavzu klasterlari), ijtimoiy tarmoq strategiyasi, psixologik triggerlar |

`ig-audience-insights` va `ig-hook-extractor` raqobatchilar postlarini avtomatik o'qish uchun ixtiyoriy Apify kalitini ishlatadi (`APIFY_TOKEN`); kalitsiz ham ishlaydi (havola/skrinshot bilan).
Strategiya va raqamlar: `docs/kontent-strategiya.md`.

## Video va animatsiya skill'lari

Videoni har xil uslubda yasash uchun (kinetik matn, o'tishlar, subtitrlar, tayyor bloklar, mashhur video uslublari). O'zgartirilmagan holda olingan.

| Skill | Manba | Nima uchun |
|---|---|---|
| `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `style-sampling`, `reverse-any-video` | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) `skills/` (Apache-2.0, `LICENSE-hyperframes`, commit `c643c1d`) | HTML'dan video: animatsiya, render, ~450 ta tayyor blok (o'tishlar, kinetik matn, subtitr, grafik), musiqa/ovoz/effektlar, tayyor uslublar (Finance/Science/Collage explainer), boshqa videoni qayta yasash |
| `motion-doctrine`, `cut-the-curve`, `seam-craft`, `captions-overlay` | o'sha repo, `.claude/skills/` | Harakat qoidalari: sahnalar bitta uzluksiz kamera harakatidek ko'rinishi, zoom/blur o'tishlar, kaskadli kirish, subtitr joylashuvi |
| `remotion-best-practices`, `remotion-markup`, `remotion-interactivity`, `remotion-captions`, `remotion-create`, `remotion-render` | [remotion-dev/skills](https://github.com/remotion-dev/skills) (commit `10b5cd0`) | React (Remotion) bilan video: animatsiya, vaqt, o'tishlar, subtitrlar, render |

Talablar: Node.js 22+ va FFmpeg (HyperFrames CLI `npx hyperframes`). Remotion'ning o'zi alohida litsenziyaga ega: shaxslar va 3 kishigacha bo'lgan jamoalar uchun bepul, kattaroq kompaniyalarga pullik ([remotion.dev/license](https://remotion.dev/license)).

## Jiddiy, kattalar uchun kontent (hujjatli, kinematografik)

Bolalarcha «kartochka va emoji» ko'rinishidan chiqish uchun: hujjatli film uslubi, jurnalistik tushuntirish, kino titrlari va kattalar auditoriyasi uchun Reels strategiyasi. Hammasi MIT litsenziyali, o'zgartirilmagan.

| Skill | Manba | Nima uchun |
|---|---|---|
| `cinematic-film` | [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) `bf43556` (`LICENSE-cinematic-skill`) | Diktor ovozli hujjatli film: bitta uzluksiz kamera fotosuratlar, hujjatlar, xaritalar va katta raqamlar ustidan o'tadi; har muhr va raqam diktor so'ziga tushadi. Tarix, true crime, biografiya, ilm-texnika |
| `vox-explainer`, `title-sequence-3d`, `reference-to-motion`, `reel-export`, `animated-chart`, `milestone-reveal`, `motion-effects`, `motion-brief-writer`, `motion-prompt-writer`, `brand-intake` | [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) `229022e` (`LICENSE-motion-graphics-skills`) | Vox uslubidagi hujjatli tushuntirish (yirtilgan qog'oz, halftone, qalin shrift), kinematografik 3D titr, yoqqan videodan sahna rejasi, jonli grafik/raqamlar, Reels formatiga to'g'ri eksport (xavfsiz zona) |
| `storycraft` | [mblode/video-studio](https://github.com/mblode/video-studio) `429df91` (`LICENSE-video-studio.md`) | Hikoya qurish (Pixar'ning 22 qoidasi, beat sheet, ssenariy). Ba'zi havolalari shu repodagi `seedance` skill'iga ishora qiladi — u olinmagan (pullik AI video xizmati) |
| `viral-instagram-reels`, `viral-short-form`, `viral-short-form-ideas`, `viral-captions-and-ctas` | [vyralcontent/content-skills](https://github.com/vyralcontent/content-skills) `349e495` (`LICENSE-vyral-content-skills`) | Begona auditoriyaga yetadigan Reels ssenariysi, nega Reel «yiqilgani»ni tahlil, ko'p g'oya, saqlash va ulashishga olib keladigan izoh/ekran matni |
| `astra-animation` | [systoai-design/astra-animation](https://github.com/systoai-design/astra-animation) `a98742e` (MIT, `LICENSE-astra-animation`) | 3D reklama filmi qoidalari: mahsulot ekrandan tashqarida turgan jism bo'lsin, asosiy/yon/kontur yorug'lik, bitta «saqlangan» rang, silliq kamera; `scripts/motion_check.py` kamera sakrashlarini, `scripts/check_film.py` tayyor faylni tekshiradi. Faqat matn va skriptlar olingan, katta media fayllar olinmagan (rasm havolalari asl repoda ochiladi) |
