# 창 규칙과 단축키 설정, 실행 중 설정 적용

[English](configuration.md) · [JSON 예제](../examples/live.json) · [Jihoop 예제](../examples/placement.jhp) · [실행 옵션](guide.ko.md)

## 앱을 열어 둔 채로 설정 바꾸기

저장소 루트에서 예제 파일을 복사해 실행하세요. 제어 소켓은 본인만 접근할 수 있는 디렉터리 안에 절대 경로로 지정해야 합니다.

```sh
dir=$(mktemp -d)
cp examples/live.json "$dir/profile.json"
./out/jwc --check-config "$dir/profile.json"
./out/jwc --config "$dir/profile.json" --control "$dir/control" &
```

**Super+F1**을 누르면 단축키 목록이 열립니다. **Esc**로 닫고 `$dir/profile.json`에서 `Super+F1`의 값을 `shortcuts`에서 `overview`로 바꿔 저장하세요. **Super+F5**로 설정을 다시 읽으면 **Super+F1**로 전체 보기를 열 수 있습니다. 원래 터미널에서도 설정을 적용하고 오류를 확인할 수 있습니다.

```sh
./out/jwc ctl "$dir/control" reload-config
./out/jwc ctl "$dir/control" status
./out/jwc ctl "$dir/control" list
```

별도 스레드에서 처음 지정한 JSON 파일을 읽고 검증하는 동안에도 앱을 계속 사용할 수 있습니다. 적용을 마치면 제어 명령이 `ok`를 반환합니다. 오류가 있으면 이전 설정을 유지합니다. `status`의 `config_pending`은 작업 진행 여부를 표시합니다. `config_revision`은 설정 파일 없이 시작하면 0, 파일을 지정하면 1이며 설정을 성공적으로 읽을 때마다 1씩 증가합니다.

- 설정 적용에 성공하면 열린 패널을 닫고 창 배치 미리보기를 취소합니다. 이전 실행기에서 클릭한 항목의 자리에 새 앱이 등록돼도 해당 앱이 실행되지 않습니다.
- 창 규칙은 이후에 열리는 창부터 적용됩니다. 기존 앱과 스크롤 열 너비는 유지하고 자동 시작 앱은 다시 실행하지 않습니다.
- 변경한 작업 공간 설정은 즉시 적용하고 삭제한 항목은 기본값으로 돌립니다. 수정하지 않은 항목은 실행 중에 조정한 값을 유지합니다. 실행 옵션으로 지정한 `--layout`과 `--wallpaper`가 우선합니다.
- 128 KiB 이하의 일반 파일을 사용하세요. 한 번에 하나의 설정 파일을 읽으며 검증 제한 시간은 1.5초입니다. 셸을 교체하는 중이라면 교체가 끝난 후 다시 읽으세요.
- `shell` 또는 `plugin`을 바꾸려면 새 세션이 필요합니다. [Jihoop 설정 예제](../examples/placement.jhp)는 `publish_with`로 같은 형식의 설정을 출력합니다. 시작할 때와 `--check-config` 검사 때 `.jhp` 파일을 실행하므로 신뢰하는 코드만 사용하세요. 실행 중에는 정적 JSON만 다시 읽을 수 있습니다.
- 설정 패널의 **F5**는 [테마](themes.ko.md)를 다시 읽습니다. `reload-shell`은 [셸 프로세스](shell.ko.md)를 교체합니다.

## 새 창 배치하기

`ctl … list`로 실제 창의 `app_id`와 `title`을 확인하세요. 일반 창이 처음 나타날 때 규칙을 위에서부터 최대 64개까지 확인합니다. 대화상자는 부모 창을 따라갑니다. 첫 번째로 일치한 규칙 하나가 배치를 결정합니다. 일치한 규칙이 없는 창은 기존 [창 배치 플러그인](shell.ko.md)이 처리합니다.

```json
{
  "rules": [
    { "title": "Picture-in-Picture", "pinned": true, "size": [416, 234], "position": [100, 100] },
    { "app_id": "org.example.editor", "workspace": 1, "column_width": 60 }
  ]
}
```

조건과 배치 항목을 각각 하나 이상 지정하세요. 지정한 조건이 모두 맞아야 하며, 영문 대소문자와 공백까지 그대로 비교합니다. 창 제목이 바뀌거나 직접 창을 옮겨도 규칙을 다시 적용하지 않습니다.

| 항목 | 의미 |
| --- | --- |
| `app_id` | 앱 ID 전체와 일치해야 합니다. UTF-8 기준 1~256바이트입니다. |
| `title` | 처음 표시되는 제목에 포함된 문자열입니다. UTF-8 기준 1~256바이트입니다. |
| `workspace` | 창을 열 공간 번호 1~4입니다. 앱 실행 항목에 지정한 위치보다 우선합니다. 해당 공간으로 화면을 전환하는 동작은 별도입니다. |
| `pinned` | `true`이면 타일에서 분리해 같은 공간의 다른 창 위에 고정합니다. 다른 앱을 전체 화면으로 열면 가려집니다. |
| `size` | 앱 내용의 논리 픽셀 너비와 높이입니다. `[164, 96]`부터 `[8192, 8192]`까지 지정하며 제목 표시줄 높이를 따로 더합니다. 앱이 허용한 크기와 작업 영역 안에 맞춥니다. 크기만 지정하면 가운데에 놓습니다. |
| `position` | 창을 놓고 남은 가로·세로 여백을 기준으로 한 정수 백분율입니다. `[0, 0]`은 왼쪽 위, `[50, 50]`은 가운데, `[100, 100]`은 오른쪽 아래입니다. |
| `column_width` | 스크롤 배치에서 새 열에 적용할 너비입니다. 25~100%로 지정합니다. |

크기와 위치는 자유 배치에서 사용할 값입니다. 타일 배치 중에도 지정한 크기와 위치로 창을 열려면 `pinned`를 `true`로 설정하세요.

## 단축키 지정하기

```json
{
  "apps": [{ "name": "Jem", "argv": ["jem"], "key": "Shift+e" }],
  "bindings": {
    "Super+Space": "none",
    "Super+Enter": "launcher",
    "Super+Shift+Enter": "terminal",
    "Super+F4": "workspace-3",
    "Super+Shift+F4": "send-3"
  }
}
```

`bindings`에는 `Super+키` 또는 `Super+Shift+키`를 쓰고 앱 항목의 `key`에는 `Super+`를 생략하세요. **Ctrl+Alt**도 **Super**와 같은 역할을 합니다. 미국식 키보드에서 Shift를 누르지 않은 상태의 문자나 `Space`, `Tab`, `Return`, `Enter`, `BackSpace`, `PageUp`, `Left`, `F1`~`F12` 같은 키 이름을 사용하세요. 영문 대소문자는 같은 키로 처리하며 Shift 조합은 `Shift+`를 명시해야 합니다. Esc, 보조 키, 알 수 없는 동작, 별칭이나 앱 키를 포함한 중복 단축키는 허용하지 않습니다.

각 키 조합은 해당 기본 단축키 하나만 덮어씁니다. 특정 조합을 끄려면 `none`을 지정하세요. 동작 이름을 직접 실행하므로 다른 단축키를 재지정해도 연쇄적으로 바뀌지 않습니다. 셸의 단축키 안내에는 기본 조합이 표시됩니다.

| 용도 | 동작 이름 |
| --- | --- |
| 데스크톱 | `launcher`, `overview`, `settings`, `shortcuts`, `terminal`, `show-desktop`, `toggle-motion`, `reload-config`, `end-session` |
| 창 관리 | `window-menu`, `next-window`, `prev-window`, `move`, `resize`, `maximize`, `restore`, `pin`, `fullscreen`, `minimize`, `close` |
| 배치 | `cycle-layout`, `layout-float`, `layout-master`, `layout-grid`, `layout-scroll`, `narrower`, `wider`, `center-column` |
| 창 선택과 위치 교환 | `focus-left`, `focus-right`, `focus-up`, `focus-down`, `swap-left`, `swap-right`, `swap-up`, `swap-down` |
| [열 합치기와 분리](columns.ko.md) | `join-left`, `join-right`, `split-left`, `split-right` |
| 공간 전환 | `workspace-1`~`workspace-4`, `workspace-next`, `workspace-prev`, `workspace-back` |
| 창과 함께 이동 | `send-1`~`send-4`, `send-next`, `send-prev`, `send-back` |
