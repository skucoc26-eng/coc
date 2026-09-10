# coc — Code on Campus

캠퍼스의 문제를 코드로 해결하는 coc 팀 소개 사이트입니다. HTML·CSS 정적 사이트로 별도 설치나 빌드가 필요 없습니다.

## 미리 보기

`index.html`을 브라우저에서 여세요. 인터넷 연결 시 Google Fonts를 사용하며, 연결이 없으면 시스템 글꼴로 표시됩니다.

## GitHub Pages 배포

1. 배포할 GitHub 저장소를 준비합니다.
2. 이 폴더의 내용 전체를 저장소 루트에 넣습니다. `.github/workflows/pages.yml`과 `.nojekyll`도 포함합니다.
3. 저장소 Settings → Pages → Build and deployment → Source를 **GitHub Actions**로 설정합니다.
4. `main` 브랜치에 푸시하면 포함된 워크플로가 사이트를 배포합니다. Actions에서 수동 실행도 가능합니다.
5. 완료 후 Settings → Pages에 표시되는 주소로 접속합니다.

상대 경로를 사용하므로 사용자 사이트와 프로젝트 사이트 모두 지원합니다. 조직 규칙과 저장소 공개 여부에 따라 Pages 사용 가능 여부는 달라질 수 있습니다.

## 편집

- `index.html`: 팀 소개, 프로젝트 설명과 링크
- `style.css`: 색상, 레이아웃, 반응형 화면
- `favicon.svg`: 브라우저 탭 아이콘

스쿠잇과 COC Note 소개는 각 저장소 README를 바탕으로 작성했습니다. 프로젝트 이미지는 HTML·CSS로 만든 콘셉트 일러스트이며 실제 앱 화면이 아닙니다. 팀 연락처와 운영 중인 서비스 URL은 확인되지 않아 임의로 넣지 않았습니다.
