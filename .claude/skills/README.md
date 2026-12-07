# Kontent skill'lari (Claude Code)

Bu papkadagi skill'lar Claude bilan Instagram Reels kontentini rejalashtirish, hook (birinchi 3 soniya), izoh va hashtag yozish uchun. Hammasi MIT litsenziyali ochiq manbadan olingan, o'zgartirilmagan:

| Skill | Manba | Nima uchun |
|---|---|---|
| `ig-content-planner`, `ig-hook-extractor`, `ig-caption-writer`, `ig-hashtag-strategist`, `ig-profile-optimizer`, `ig-repurposer`, `ig-carousel-planner`, `ig-humanizer`, `ig-audience-insights` | [sergebulaev/instagram-skills](https://github.com/sergebulaev/instagram-skills) (`LICENSE-instagram-skills`) | Instagram uchun reja, hook, izoh, hashtag, profil. Yordamchi kod: `.claude/lib`, `.claude/scripts`, qoidalar: `.claude/references` (masalan `algorithm-heuristics.md`) |
| `viral-hooks` | [rediumvex/viral-hooks-skill](https://github.com/rediumvex/viral-hooks-skill) | 100 ta viral hook formulasi (`hooks-database.md`) |
| `content-strategy`, `social`, `marketing-psychology` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`LICENSE-marketingskills`) | Kontent arxitekturasi (ustunlar, mavzu klasterlari), ijtimoiy tarmoq strategiyasi, psixologik triggerlar |

`ig-audience-insights` va `ig-hook-extractor` raqobatchilar postlarini avtomatik o'qish uchun ixtiyoriy Apify kalitini ishlatadi (`APIFY_TOKEN`); kalitsiz ham ishlaydi (havola/skrinshot bilan).
Strategiya va raqamlar: `docs/kontent-strategiya.md`.
