# VinylStage.github.io

VinylStage 링크 모음 페이지. https://vinylstage.github.io/

## 구성

- `index.html` 한 장. 빌드 없음, GitHub Pages가 main을 그대로 배포
- 디자인은 블로그 Vinyl's Log(vinylims.com, VinylStage/vinylog)의 토큰을 따른다: 배경 #0A0E17, 표면 #111827, 텍스트 #E2E8F0, 이야기 축 빨강 #DC2626, 개발 축 파랑 #3B82F6, Pretendard
- 레이아웃은 일반적인 링크트리 형식: 프로필, 소개, 버튼 목록, 소셜 아이콘
- 버튼 순서: 블로그(강조) → 게임, 호러 스토리 생성기 → YouTube, 네이버 블로그 → 포트폴리오, 외주 문의, GitHub
- 아이콘: Lucide(ISC), Simple Icons(CC0)의 SVG 경로를 인라인 `<symbol>`로 포함. LinkedIn 아이콘은 직접 그린 도형

## 반응형 기준

| 폭 | 변화 |
| --- | --- |
| 380px 이하 | 여백, 아바타, 버튼 글자 축소 |
| 381 ~ 767px | 기본 |
| 768px 이상 | 아바타, 제목, 버튼 높이 확대. 본문 폭 최대 600px |

## 링크 수정

`<ul class="links">` 안 `<li>` 하나가 버튼 하나. 아이콘 색은 `story`(빨강), `dev`(파랑) 클래스로 정한다.
