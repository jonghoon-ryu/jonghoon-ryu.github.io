# 사이트 공개 / 비공개 전환 방법

블로그는 2026-12-27 에 비공개로 바꾸었다가 2026-12-30 에 다시 공개했습니다. 시뮬레이터 앱은 아직 비공개입니다.
아래는 비공개 상태에서 다시 공개하는 순서입니다. 블로그에는 이미 적용했습니다.

| 대상 | 지금 상태 | 공개로 바꾸는 법 |
|---|---|---|
| 블로그 (`jonghoon-ryu.github.io`) | 공개, 메뉴에는 학습 계획만 보임 (전체 메뉴는 `_config.yml` 의 `show_menu: true`) | [1. 블로그](#1-블로그-공개하기) |
| 시뮬레이터 앱 (`ftl-visual-simulator-app`) | 저장소 비공개, 사이트 꺼짐 | [2. 시뮬레이터 앱](#2-시뮬레이터-앱-공개하기) |

블로그의 "시뮬레이터 실행" 페이지가 앱 사이트로 연결되므로, 둘 다 공개할 때는 앱을 먼저 여는 것이 좋습니다.

## 1. 블로그 공개하기

**1) `_config.yml` 을 고칩니다.**

- `show_menu: false` 를 `show_menu: true` 로 바꿉니다.
- `exclude:` 줄부터 파일 끝까지 지웁니다.

고친 뒤 파일의 끝부분은 이렇게 됩니다.

```yaml
markdown: kramdown

show_menu: true
```

일부만 공개하려면 `exclude:` 목록에서 공개할 폴더의 줄만 지웁니다. 이때 `show_menu` 를 `true` 로 하면 메뉴 전체가 나타나서, 아직 제외된 글의 링크는 404 가 됩니다. 보이지 않을 항목은 `_layouts/default.html` 의 메뉴에서도 빼야 합니다.

**2) 이 `README.md` 를 지우거나 제목을 바꿉니다.**

**3) 커밋하고 push 합니다.**

```bash
git add _config.yml README.md
git commit -m "사이트 다시 공개"
git push origin main
```

**4) 저장소를 공개로 바꿉니다.**
블로그 저장소의 Settings → General → 맨 아래 Danger Zone → Change repository visibility → Public

**5) Pages 가 꺼져 있으면 다시 켭니다.**
Settings → Pages → Build and deployment → Source 를 **Deploy from a branch** 로, Branch 를 `main` 과 `/ (root)` 로 선택하고 Save

터미널에서 하려면 4)~5) 대신 아래 명령을 실행합니다. 두 번째 명령은 Pages 가 이미 켜져 있으면 오류가 나는데, 무시해도 됩니다.

```bash
gh repo edit jonghoon-ryu/jonghoon-ryu.github.io --visibility public
gh api -X POST repos/jonghoon-ryu/jonghoon-ryu.github.io/pages -f build_type=legacy -f 'source[branch]=main' -f 'source[path]=/'
```

**6) 확인합니다.** 1~2분 뒤 <https://jonghoon-ryu.github.io/> 에 메뉴가 보이면 끝입니다. 예전 화면이 나오면 캐시 때문이니 10분쯤 뒤에 다시 엽니다.

## 2. 시뮬레이터 앱 공개하기

**1) 저장소를 공개로 바꿉니다.**
앱 저장소의 Settings → General → 맨 아래 Danger Zone → Change repository visibility → Public

**2) Pages 를 다시 켭니다.** 비공개로 바꿀 때 Pages 설정이 꺼졌으므로 꼭 필요합니다.
Settings → Pages → Build and deployment → Source 를 **GitHub Actions** 로 선택

**3) 배포를 한 번 실행합니다.**
Actions → Deploy to GitHub Pages → Run workflow → `main`

**4) 확인합니다.** 배포가 끝나면 <https://jonghoon-ryu.github.io/ftl-visual-simulator-app/> 이 열립니다.

터미널에서 하려면 1)~3) 대신 아래 명령을 차례로 실행합니다.

```bash
gh repo edit jonghoon-ryu/ftl-visual-simulator-app --visibility public
gh api -X POST repos/jonghoon-ryu/ftl-visual-simulator-app/pages -f build_type=workflow
gh workflow run deploy.yml -R jonghoon-ryu/ftl-visual-simulator-app
```

새 버전의 `gh` 는 `gh repo edit` 명령에 `--accept-visibility-change-consequences` 옵션을 붙이라고 할 수 있습니다.

## 다시 비공개로 돌리기

- **블로그:** `git log --oneline -- _config.yml` 로 "사이트 다시 공개" 커밋을 찾아 `git revert <커밋>` 후 push 하고, 저장소를 Private 으로 바꿉니다.
- **앱:** 저장소를 Private 으로 바꿉니다. 무료 요금제에서는 사이트도 함께 꺼집니다.
