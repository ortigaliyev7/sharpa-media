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
