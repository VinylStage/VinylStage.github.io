# VinylStage.github.io

VinylStage 링크 모음 페이지. https://vinylstage.github.io/

## 구성

- `index.html` 한 장. 빌드 없음, GitHub Pages가 main을 그대로 배포
- 레이아웃은 일반적인 링크트리 형식: 프로필, 소개, 버튼 목록, 소셜 아이콘
- 버튼 순서: 블로그 Vinyl's Log(강조) → 비닐무대 YouTube → 포트폴리오, GitHub
- `게임과 영상` 묶음: 코인세탁소 → 국제누수조사국 홈페이지, YouTube, Instagram → 티라노 vs 호랑이 → 스튜디오 GitHub. 열리는 페이지가 있는 것만 넣는다
- `준비 중인 게임` 묶음: 안전수칙은 피로 쓰여진다 → 굿보이 → 마르기 전에. 아직 열 페이지가 없어 `<a>` 대신 `<div>`로 두고, 페이지가 생기면 `게임과 영상`으로 옮긴다
- 아이콘: Lucide(ISC), Simple Icons(CC0)의 SVG 경로를 인라인 `<symbol>`로 포함. LinkedIn 아이콘은 직접 그린 도형

## 색

블로그(vinylims.com)의 네이비 배경과 레드 정체성을 유지하되, 다크 테마 가이드에 맞춰 강조색을 하나로 줄이고 채도를 낮췄다.

| 토큰 | 값 | 용도 | 대비(배경 기준) |
| --- | --- | --- | --- |
| bg | #0A0E17 | 배경(블로그와 동일) | |
| surface | #121826 | 버튼 | |
| text | #E6E8EC | 본문. 순백 대신 약간 어두운 흰색 | 14.5:1 (surface) |
| text-soft | #9AA3B2 | 보조 글, 아이콘 | 7.6:1 |
| text-faint | #808A9B | 작은 글 | 5.5:1 |
| crimson | #C8323F | 아바타 테두리, 강조 버튼 테두리, hover 테두리(글자에는 쓰지 않음) | 3.7:1 |
| crimson-text | #E8838C | 태그라인, 강조 아이콘 | 7.4:1 |
| wine | #3A0E16 | 강조 버튼 채움 | 글자 #E6E8EC 13.7:1 |

근거
- Material Design 다크 테마: 어두운 배경에서 채도 높은 색은 번져 보이므로 피하고, 순백 대신 약간 어두운 흰색을 쓴다 (https://m2.material.io/design/color/dark-theme)
- 강조색은 버튼, 제목 같은 작은 면적에만 쓰고 60-30-10 비율을 지킨다 (https://madegooddesigns.com/red-color-palette/)
- 크림슨, 와인 계열 값은 Crimson Velvet Night 팔레트(#3b0b17, #7b1020, #c72c41)를 네이비 배경에 맞게 조정 (https://filmora.wondershare.com/video-creative-tips/vampire-color-palette.html)
- 이전 시안의 파랑 #3B82F6 아이콘은 제거. 레드와 파랑을 같이 쓰면 강조가 둘로 갈린다
- 대비는 WCAG 상대 휘도 공식으로 계산. 본문 4.5:1 이상

## 반응형 기준

| 폭 | 변화 |
| --- | --- |
| 380px 이하 | 여백, 아바타, 버튼 글자 축소 |
| 381 ~ 767px | 기본 |
| 768px 이상 | 아바타, 제목, 버튼 높이 확대. 본문 폭 최대 600px |

## 링크 수정

`<ul class="links">` 안 `<li>` 하나가 버튼 하나. 강조는 `featured` 클래스 하나만 쓴다.
