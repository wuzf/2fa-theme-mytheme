# 2FA 커뮤니티 테마

**[온라인에서 테마 체험](https://2fa-themes.pages.dev/)**

이곳은 [2FA](https://github.com/wuzf/2fa) 커뮤니티 테마를 배포하는 공개 저장소입니다. 제작자가 완성된 테마 패키지를 풀 리퀘스트(PR)로 제출하고 관리자가 검토 후 병합하면 커뮤니티 카탈로그를 지원하는 2FA 버전에서 해당 테마를 바로 선택할 수 있습니다.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · **[한국어](README.md)** ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

테마 패키지는 이 저장소에 보관합니다. 제작자는 출처를 밝히기 위해 개인 저장소 주소를 선택적으로 첨부할 수 있습니다. 제작자가 저장소를 삭제하거나 이름을 바꾸거나 비공개로 전환하거나 관리를 중단해도 병합된 테마는 여기에 남고 이미 설치한 테마에도 영향이 없습니다.

## 테마 사용하기

2FA에서 **설정 → 모양과 테마 → 테마 → 커뮤니티 테마** 메뉴를 열어 테마를 선택하고 미리 본 다음 적용하세요. 테마는 2FA 2.0.0부터 지원합니다. 이전 버전은 먼저 업그레이드하세요. 카탈로그를 일시적으로 불러올 수 없다면 `themes/<manifest.id>/2fa-theme.zip` 파일을 다운로드한 뒤 **모양과 테마** 메뉴에서 가져오세요.

개인 테마는 카탈로그에 등록하지 않아도 파일이나 개인 저장소 URL로 가져올 수 있습니다.

직접 테마를 만들려면 [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template) 템플릿으로 시작하세요. 형식과 API는 본 프로젝트의 [사용자 지정 테마](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) 및 [전체 프런트엔드 테마와 SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) 문서를 참고하세요. 두 문서 모두 중국어로 작성되어 있습니다.

## 테마 제출 및 업데이트

자세한 절차는 [기여 가이드](../../CONTRIBUTING.md)(중국어)를 참고하세요. 각 테마의 디렉터리에는 현재 버전의 파일만 보관합니다.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   바로 설치할 수 있는 전체 테마 패키지
├── theme.json      라이선스 식별자와 제작자 저장소 URL(선택 사항)
└── LICENSE         원본 라이선스 전문
```

업데이트할 때는 같은 디렉터리의 ZIP 파일을 교체하고 `catalog.json`을 다시 생성하세요. 버전 번호로 이름을 붙인 디렉터리, 이전 버전의 ZIP 파일, 서브모듈, Git LFS 포인터는 추가하지 마세요. 관리자는 Git 커밋 기록을 통해 변경 내용을 검토합니다. 앱의 카탈로그에는 현재 버전만 표시됩니다.

`catalog.json`에 기록되는 이름, 제작자, 설명, 버전, 패키지 ID, 크기, SHA-256 해시는 실제 ZIP 파일에서 가져오거나 계산합니다. 앱은 이 저장소에서 패키지를 다운로드합니다. 메타데이터에 기재된 제작자 저장소에 접속하거나 서버에서 제작자의 빌드 스크립트를 실행하지 않습니다.

## 저장소 검사

Node.js 22 이상에서 다음 명령을 실행하세요.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

CI는 `pull_request_target`을 통해 대상 브랜치의 워크플로를 실행합니다. 검증 도구와 의존성은 PR의 기준 커밋에 고정됩니다. 제출 브랜치는 데이터로만 체크아웃하며 검증 도구가 신뢰할 수 있는 기준 트리와 파일별로 비교합니다. 일반 테마 PR에서는 `themes/**`와 `catalog.json`만 변경할 수 있습니다. 워크플로, 검증 도구, 테스트, 의존성 목록, 문서 등 다른 파일을 추가하거나 수정하거나 삭제하면 검사에 실패합니다. 제출 내용에 링크나 `node_modules`가 있어도 거부됩니다. 제출 브랜치의 `.gitignore`는 검사 범위에 영향을 주지 않습니다.

검증 도구는 파일 형식, 리소스 목록, 해시, 디렉터리 이름과 테마 ID의 일치 여부, 라이선스, 카탈로그의 일관성도 확인합니다. 워크플로에는 `contents: read` 권한만 있습니다. 시크릿을 읽거나 제출 브랜치의 JavaScript 또는 설치 스크립트를 실행하거나 제작자 저장소의 의존성을 설치하거나 PR을 자동으로 병합하지 않습니다. 테마의 기능과 디자인, 타사 자료의 사용 권한, 실행 중 동작은 관리자가 직접 검토합니다.

이 저장소의 도구 코드에는 [MIT](../../LICENSE) 라이선스가 적용됩니다. 각 테마는 해당 디렉터리와 패키지에 포함된 라이선스를 따릅니다. 타사 글꼴, 이미지 및 기타 자료에는 원래 라이선스가 유지됩니다.
