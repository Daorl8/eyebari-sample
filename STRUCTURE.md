# STRUCTURE — eyebari-sample (아이바리 EYEBARI)

배포: https://eyebari-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) · 방향성 A 「Lavender Night」 | ✅ |
| eb-hero.webp | 히어로 880×1100 (img 619758656… x144–1296 크롭) | ✅ |
| eb-w1~w4.webp | 시술 사진 1000×400 (img 582596215 · 582645416 · 584397135 · 582094458 눈 부분 크롭) | ✅ |
| eb-marcellus-v01.woff2 | Marcellus 영문 서브셋(ASCII + · – — ’) | ✅ |
| eb-pretendard-v01.woff2 | Pretendard 400–700 서브셋(화면 글자 + ASCII 전부 · R-99) | ✅ |
| og-eb-v01.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-eb-v01.png | 파비콘 180×180 (보라 바탕 E) | ✅ |
| wrangler.toml | name = eyebari-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky · EYEBARI 워드마크 + 아이바리 · 네이버 예약) → 히어로 → #led → #price(3박스) → #works(4장) → #director → 밤 띠(24 / 7) → #visit(정보표 · 구글 지도) → 푸터 → 모바일 하단 바(네이버 예약 · 카톡 · 전화)

## 토큰
mist #F5F2FA · white · lilac #EAE3F5 · lav #B9A6DE(선) · violet #5E4596 · ink #2A2140 · soft #5C5470 · night #221B33 · moon #C9B8EC · 모서리 2px
