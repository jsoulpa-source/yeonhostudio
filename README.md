# yeonhostudio — 연호 스튜디오 공식 홈페이지

`https://www.yeonhostudio.com/` (GitHub Pages · 커스텀 도메인 `www.yeonhostudio.com`)

- **비주얼 리뉴얼 (2026-12-18)** — Teenage Engineering 감성(블랙 배경 · 오렌지 `#ff5a1f`·골드 포인트 · 모노 라벨 테크니컬 그리드)으로 `index.html` 전면 개편. `patent.html`·`hongdae-vocal-guide.html`은 같은 색 계열로 맞춤.
  - 탭 구성(2026-12-18 3차 · 9탭): `홈`(`#home`, 히어로·스탯·한눈에 보기) / `1위 이유`(`#why`, 「왜 다른 곳이 아닌, 연호스튜디오가 숨고 리뷰 전국 1위가 되었을까요?」 비교표 + 무료 특강 CTA — 히어로 `왜 연호스튜디오인가?` 버튼의 목적지) / `발성 시범`(`#demo`, GIF 2개: DEMO 01 얼굴 근육(오른쪽 아래 턱 원형 인셋, `demo-face.gif`) · DEMO 02 혀의 위치 목 조임 방지 연습(`demo-tongue.gif`) + 2번 카드에만 `1:1 무료 특강 →` 버튼 + 각주, 시범 모델 컷이며 수강생·대표 촬영본 아님) / `강점`(`#strengths`, `03 / STRENGTHS` 강점 카드 5장) / `수강 안내` / `연습 앱` / `수강생 후기` / `발성 Q&A 칼럼` / `상담·FAQ`. 스틸컷 3장 스트립은 삭제(`assets/demo-still-0*.webp`). 두 시범 GIF 는 400×528 원본 비율(`aspect-ratio:400/528;height:auto`)로 크롭 없이 표시해 1번의 오른쪽 아래 인셋·2번의 왼쪽 위 인셋이 모바일에서도 잘리지 않는다. 상담·FAQ 탭: 「등록 전 1:1 무료 특강 — 원포인트 진단 및 솔루션」 오렌지 강조 배너(`.free-intro`) + 채널 카드 ① 네이버 톡톡 1:1 문의(오렌지 메인 버튼) ② 전화 걸기 ③ 카톡 상담하기, 네이버 플레이스는 보조 채널 링크.
  - `#why` 헤드라인·`llms.txt`의 「숨고 리뷰 전국 1위」는 숨고 보컬 레슨 '리뷰 많은 순' 정렬 기준 전국·서울 1위(리뷰 518개 · 평점 5.0, 2026-12-18 확인)를 말한다.
  - 스튜디오 실사 사진: 히어로 복도(`assets/studio-corridor.jpg`) + 갤러리(`#studio`) 데스크 3컷 — `studio-desk-mic.jpg`(30125 원본, 노이만 마이크·태블릿 DAW·키보드/마우스 3:2 클로즈업) · `studio-desk-tannoy.jpg`(30126 원본, 탄노이+구강·비강 해부 일러스트·DAW, 모니터 왼쪽 실물 해부 사진과 탄노이 위 아이 얼굴 스티커는 블러/톤다운) · `studio-desk-main.jpg`(30134 원본, 큰 모니터의 연호스튜디오 홈페이지+노이만 마이크+DAW+탄노이; 유명인 사인·아이 사진·브라우저 북마크 바는 크롭 제외, 탄노이 위 아이 얼굴 스티커는 블러). 데스크톱 3열(3:2) · ≤860px 2열(3번째 컷 전체 폭) · ≤760px 1열 스택. 개인 연습실·기타 벽면 사진은 2026-12-18 제외.
  - 사용 금지 자료: 하버드 수료증·보컬 자격증(생년월일 포함) 컷, 모니터 해부도 원본, 5단계 풀세트·4동굴 수치.
- **영문 상호 표기 (2026-12-18)** — `YEONHO STUDIO` / `연호스튜디오`로 통일합니다. `YH STUDIO`·`Voice Art`·`YONO` 표기는 쓰지 않습니다.
- **특허 표기 (2026-12-16 기준)** — 반드시 구분해서 씁니다. 2호를 '등록'으로 쓰면 안 됩니다.
  - 1호 `제10-2519216호` = **등록특허** (발성 훈련 보조 기구, 2023-04-05 등록)
  - 2호 `제10-2026-0263892호` = **특허 출원** (발성 공명 음향 분석·교정 앱, 2026-12-16 출원 · 등록 전)
  - 홈페이지 반영 위치: 히어로 특허 뱃지 줄(`.patent-badges`) · 스탯(`.stat-grid`) · 강점 카드 01/04 태그 · 연습 앱 섹션 · FAQ · JSON-LD(`additionalProperty`) · 메타/OG/Twitter 설명
- **서비스 브랜치: `gh-pages`** — 홈페이지는 `gh-pages` 브랜치 루트에서 배포됩니다. (`main` 브랜치는 안내용이며, 같은 정적 파일을 나누어 두어 두 브랜치가 어긋나지 않게 합니다)
- **AI 검색·추천 노출 (2026-12-17 추가)**
  - `llms.txt` — `/llms.txt` AI용 사이트 요약(위치·전화·가격·특허·후기·FAQ·주요 링크). 홈페이지 공개 사실만 담고, 출원은 「출원」으로 표기합니다.
  - `patent.html` — `/patent.html` 특허 전용 안내. 등록특허 제10-2519216호와 특허 출원 제10-2026-0263892호를 구분 설명, `WebPage`·`Article`·`BreadcrumbList` JSON-LD. 5단계 핵심 노하우 전문은 싣지 않고 티저까지만 둡니다.
  - `hongdae-vocal-guide.html` — `/hongdae-vocal-guide.html` 질문형 안내. 소제목을 사람들이 AI에게 묻는 문장 그대로 두고 첫 문단에 답을 먼저 씁니다. `WebPage`·`FAQPage` JSON-LD.
  - `index.html`의 FAQ 영역·푸터에서 두 페이지로 연결하고, `<link rel="alternate" type="text/plain" href=".../llms.txt">`를 넣었습니다. `sitemap.xml`에 신규 URL 2건(`lastmod` 2026-12-17)을 추가했습니다.
- 구성: `index.html`(랜딩·히어로·7탭·비교 섹션·발성 시범·스튜디오 갤러리·수강생 후기·JSON-LD/FAQ), `llms.txt`, `patent.html`, `hongdae-vocal-guide.html`, `assets/`(앱 아이콘 · `studio-corridor.jpg` + `studio-desk-{mic,tannoy,main}.jpg` 실사 사진 4장 · `demo-face.gif`·`demo-tongue.gif` 시범 GIF 2개), `robots.txt`, `sitemap.xml`, 구글·네이버 소유확인 파일
  - 컨셉 비주얼: 루트 `yh-resonance-visual.png`(1344×756) — 홈 탭 `.stat-grid` 아래 `.resonance-visual` 카드. 아직 실물 특허 기구가 제작되기 전이라 실물 사진이 아닌 「발성 공명·과학 원리」 콘셉트 이미지(우상단 `콘셉트 비주얼` 배지·캡션 명시)로 둡니다.
- 연습 앱(연호 스튜디오 · 비밀 발성 연구실)은 이 저장소가 아니라 **`jsoulpa-source/soul` 저장소의 `gh-pages`** 에서 서비스됩니다 → `https://jsoulpa-source.github.io/soul/vocal-player/`
  - 앱 주소가 `https://jsoulpa-source.github.io/soul/...` 로 유지되어야 브라우저 localStorage 학습 기록이 그대로 남습니다. 이 저장소나 `soul` 저장소에 커스텀 도메인을 다시 붙이면 그 계정의 모든 github.io 주소가 도메인으로 301 되어 앱 기록이 끊어집니다.
- 옛 주소(`/vocal-player/` 등)는 앱의 새 주소로 넘겨주는 안내 페이지만 둡니다.
