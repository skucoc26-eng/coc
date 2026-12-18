# Code on Campus

성결대학교 주변 음식점 서비스와 강의 필기 앱을 소개하는 정적 사이트입니다. [SKUEAT](https://github.com/skucoc26-eng/skueat)과 [COC Note](https://github.com/skucoc26-eng/memo)의 실제 사용법은 각 프로젝트에서 확인할 수 있습니다.

## 로컬 미리보기

루트의 [index.html](index.html)을 브라우저에서 열면 됩니다. 별도 빌드는 필요 없습니다. Google Fonts를 불러오지 못하면 시스템 글꼴을 사용합니다.

## 수정할 파일

| 변경 내용 | 위치 |
| --- | --- |
| 소개 문구, 프로젝트 링크 | [index.html](index.html) |
| 레이아웃, 색상, 모바일 화면 | [style.css](style.css) |
| 브라우저 탭 아이콘 | [favicon.svg](favicon.svg) |

프로젝트 그림은 HTML과 CSS로 그린 예시입니다. 실제 앱 화면과 차이가 있습니다.

## GitHub Pages 배포

1. 배포할 GitHub 저장소를 준비합니다.
2. 이 폴더의 내용 전체를 저장소 루트에 넣습니다. `.github/workflows/pages.yml`과 `.nojekyll`도 포함합니다.
3. 저장소 Settings → Pages → Build and deployment → Source를 **GitHub Actions**로 설정합니다.
4. `main` 브랜치에 푸시하면 포함된 워크플로가 사이트를 배포합니다. Actions에서 수동 실행도 가능합니다.
5. 완료 후 Settings → Pages에 표시되는 주소로 접속합니다.

상대 경로를 사용하므로 사용자 사이트와 프로젝트 사이트 모두 지원합니다. 조직 규칙과 저장소 공개 여부에 따라 Pages 사용 가능 여부는 달라질 수 있습니다.
