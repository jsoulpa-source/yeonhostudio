# yeonhostudio — 연호 스튜디오 공식 홈페이지

`https://www.yeonhostudio.com/` (GitHub Pages · 커스텀 도메인 `www.yeonhostudio.com`)

- **특허 표기 (2026-12-16 기준)** — 반드시 구분해서 씁니다. 2호를 '등록'으로 쓰면 안 됩니다.
  - 1호 `제10-2519216호` = **등록특허** (발성 훈련 보조 기구, 2023-04-05 등록)
  - 2호 `제10-2026-0263892호` = **특허 출원** (발성 공명 음향 분석·교정 앱, 2026-12-16 출원 · 등록 전)
  - 홈페이지 반영 위치: 히어로 특허 뱃지 줄(`.patent-badges`) · 스탯(`.stat-grid`) · 강점 카드 01/04 태그 · 연습 앱 섹션 · FAQ · JSON-LD(`additionalProperty`) · 메타/OG/Twitter 설명
- **서비스 브랜치: `gh-pages`** — 홈페이지는 `gh-pages` 브랜치 루트에서 배포됩니다. (`main` 브랜치는 안내용)
- 구성: `index.html`(랜딩·히어로·6탭·수강생 후기·JSON-LD/FAQ), `assets/`(앱 아이콘), `robots.txt`, `sitemap.xml`, 구글·네이버 소유확인 파일
  - 컨셉 비주얼: 루트 `yh-resonance-visual.png`(1344×756) — 홈 탭 `.stat-grid` 아래 `.resonance-visual` 카드. 아직 실물 특허 기구가 제작되기 전이라 실물 사진이 아닌 「발성 공명·과학 원리」 콘셉트 이미지(우상단 `콘셉트 비주얼` 배지·캡션 명시)로 둡니다.
- 연습 앱(연호 스튜디오 · 비밀 발성 연구실)은 이 저장소가 아니라 **`jsoulpa-source/soul` 저장소의 `gh-pages`** 에서 서비스됩니다 → `https://jsoulpa-source.github.io/soul/vocal-player/`
  - 앱 주소가 `https://jsoulpa-source.github.io/soul/...` 로 유지되어야 브라우저 localStorage 학습 기록이 그대로 남습니다. 이 저장소나 `soul` 저장소에 커스텀 도메인을 다시 붙이면 그 계정의 모든 github.io 주소가 도메인으로 301 되어 앱 기록이 끊어집니다.
- 옛 주소(`/vocal-player/` 등)는 앱의 새 주소로 넘겨주는 안내 페이지만 둡니다.
