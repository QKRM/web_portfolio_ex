# Web Portfolio — 3 Projects

세 개의 React + Vite 프로젝트를 한 페이지에서 미리보기로 모아 보여주는 포트폴리오 사이트.

**라이브:** https://qkrm.github.io/web_portfolio_ex/

## 포함 프로젝트

| # | 이름 | 설명 | 경로 |
|---|------|------|------|
| 01 | ESSENCE LAB | 아티장 향수 연구소 리디자인 | [`/lelabo-redesign/`](./lelabo-redesign/) |
| 02 | ROM&ND | 코스메틱 쇼케이스 | [`/rom-nd/`](./rom-nd/) |
| 03 | SERENIQ | 친환경 스킨케어 브랜드 | [`/web_portfolio2/`](./web_portfolio2/) |

## 구조

루트 `index.html` 이 랜딩(갤러리)이며, 각 프로젝트의 빌드 결과물(`vite build` 산출물)을
하위 폴더로 포함한다. 각 프로젝트의 `base` 는 `/web_portfolio_ex/<name>/` 로 설정됨.

## 배포

`main` 브랜치 push 시 `.github/workflows/deploy.yml` 이 GitHub Pages 로 자동 배포한다.
(첫 실행에서 `configure-pages` 가 Pages 를 자동 활성화)
