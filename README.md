# VinylStage.github.io

VinylStage 링크 모음 페이지. https://vinylstage.github.io/

## 구성

- `index.html` 한 장. 빌드 없음, GitHub Pages가 main을 그대로 배포
- 폰트: Pretendard(jsDelivr CDN), Archivo(Google Fonts)
- 레코드 메타포: 커버(이름, 소개) + A면(일: 포트폴리오, 외주 문의, GitHub, LinkedIn, 블로그) + B면(그 밖의 기록: YouTube, 네이버 블로그, Instagram, Spotify)
- 링크에 마우스를 올리거나 키보드 포커스를 주면 커버의 레코드가 회전. `prefers-reduced-motion`이면 회전 없음

## 반응형 기준

| 폭 | 레이아웃 |
| --- | --- |
| 380px 이하 | 한 단, 여백과 레코드 축소 |
| 599px 이하 | 한 단, 링크 오른쪽 도메인 표기 숨김 |
| 600 ~ 899px | 한 단(최대 480px), 도메인 표기 |
| 900px 이상 | 두 단, 왼쪽 커버 고정(sticky), 오른쪽 링크 목록 |

## 링크 수정

`index.html`의 `<ol class="tracks">` 안 `<li>` 하나가 링크 하나. 번호(A1, B1 등)는 순서대로 직접 적는다.
