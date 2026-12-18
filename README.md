# 뽑기점 v2.9 — 정적 웹 배포 패키지

「뽑기점 — 캡슐 타로 · 한복 사주 상담」 v2.9(`apps/claw-tarot/index.html`, 미니앱 `ffe43256-1111-421c-9e24-dab577244dc8`)를
**Pickle 미니앱 브리지 없이 일반 웹 브라우저**(카톡 인앱 · iOS Safari · Android Chrome · 데스크톱)에서 열도록 만든 정적 배포 세트입니다.
서버 로직·외부 요청·쿠키·분석 도구가 없고, 입력값(생년월일·질문 등)은 브라우저 밖으로 나가지 않습니다(localStorage만 사용).

- 목표 주소(빌드 기준): `https://thguss.github.io/ppopgijeom/` — `canonical`, `og:url`, `og:image`, `robots.txt`, `sitemap.xml`이 이 주소 기준입니다.
- 주소가 바뀌면 `SITE_URL=https://... python3 work/ppopgijeom_web/build_web.py`로 다시 빌드하세요(404의 돌아가기 링크도 SITE 경로에 맞춰 바뀝니다).

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 배포 본체 — v2.9 원본에 `<head>`(title·description·OG/Twitter·favicon·theme-color)만 추가(기능 코드 무변경, 266KB) |
| `cards/card_00.webp` … `card_21.webp` | 2.5D 타로 22장 아트 |
| `tiger.png`, `gacha_*.webp`, `dome_caps.webp` | 한복 아기 호랑이 · 가챠 머신 에셋 |
| `og-image.png` | 공유 미리보기 카드 1200×630 |
| `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` | 아이콘 |
| `404.html` | 없는 주소용 안내 페이지(GitHub Pages·Cloudflare Pages 모두 404 상태로 서빙) |
| `robots.txt`, `sitemap.xml`, `.nojekyll` | 검색 안내·사이트맵·정적 호스팅 보조 |

## 배포 방법 (무료 정적 호스팅)

### A. Cloudflare Pages (Direct Upload) — 계산기와 같은 방식

1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages → Direct Upload** (또는 `wrangler pages deploy <이 폴더> --project-name ppopgijeom`).
2. 프레임워크 프리셋 `None`, 빌드 명령 비움, 출력 디렉터리 = 이 폴더(`deploy/ppopgijeom`).
3. 배포 후 `https://ppopgijeom.pages.dev/` (또는 실제 주소)를 열어 확인하고, 주소가 다르면 위 `SITE_URL`로 재빌드해 다시 올립니다.
4. `404.html`이 있으므로 없는 주소는 404 상태로 안내 페이지가 뜹니다(계산기 때의 soft 404 문제 없음).

### B. GitHub Pages (프로젝트 사이트)

1. 새 저장소(예: `ppopgijeom`)를 만들고 이 폴더 내용을 루트에 올립니다.
2. Settings → Pages → Deploy from a branch → `main` / `/(root)`.
3. `SITE_URL=https://<계정>.github.io/ppopgijeom/ python3 work/ppopgijeom_web/build_web.py` 후 다시 커밋합니다.

## 검증 (Playwright, 로컬 정적 서버)

- 스크립트: `work/ppopgijeom_web/verify_web.py` → 결과 `work/ppopgijeom_web/qa_web_report.json`, 캡처 `work/ppopgijeom_web/screens/`
- 390×844 라이트·다크 / 1366×768 데스크톱 / 카카오톡 인앱 UA / Web Share 모의(성공·취소 폴백)
- 확인 항목: 타로 1장 → 3장 스프레드 → 사주 3마디 → 질문 칩 → 위기·의료 가드, 공유 PNG 1080×1350 3종 생성·다운로드,
  콘솔 에러·경고 0, 가로 넘침 0, 이미지 전부 로드, 외부 요청 0, 이벤트 로그(`pk.events.v1`) 개인정보 미포함.
- 원본 미니앱 파일 `apps/claw-tarot/index.html`(sha256 `655856a7…`)은 수정하지 않았습니다.
