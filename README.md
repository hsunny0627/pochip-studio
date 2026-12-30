# pochip-studio

Source for the **Korea Pocket Sheet** free web card and catalog page by Pochip Studio.

- Live site: https://hsunny0627.github.io/pochip-studio/
- Korean webtool (free): https://hsunny0627.github.io/pochip-studio/tools/store-close-calculator/ — 소상공인 폐업·양도 정산 계산기 (100% browser-local, no sign-up, no server requests).
- Korean guides (free, 3 articles): https://hsunny0627.github.io/pochip-studio/tools/store-close-calculator/guides/ — 폐업·양도 체크리스트와 권리금 8.8% 원천징수 / 희망리턴패키지 점포철거비 / 보증금·원상복구·미지급금 정산 표.
- What's here: a free 15-phrase Korean travel card (Hangul, romanization, English, Copy + Listen buttons), the catalog of 14 printable PDFs with Gumroad and Ko-fi links, and the Korean store-closure calculator.
- Static site: plain HTML/CSS/JS. No build step, no trackers, no external requests, system fonts only.

## Files

- `index.html` — the whole page (styles and script are inline), including the Korean webtool banner
- `tools/store-close-calculator/index.html` — Korean store-closure / transfer calculator + BEP mini-calc + checklist (single file, no external requests)
- `tools/store-close-calculator/guides/` — 3 SEO guides + hub (`guides.css`, per-guide `index.html`, `assets/og-*.png`) with Article/FAQPage/BreadcrumbList JSON-LD, calculator CTA and pro-kit CTA
- `assets/card-01.webp` … `card-14.webp` — square product cover thumbnails
- `assets/og.png` — social preview image (1200 × 630)
- `sitemap.xml`, `robots.txt` — for search engines

## Notes

- Text, layout and cover images in this repository are original works of Pochip Studio.
- The 15 phrases and public phone numbers are provided as travel help and can change; check official sources before relying on them.
