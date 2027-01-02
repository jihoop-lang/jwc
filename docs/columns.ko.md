# 스크롤 배치에서 한 열에 여러 창 놓기

[English](columns.md) · [스크롤 조작법](guide.ko.md#스크롤-배치) · [JWC 소개](../README.ko.md)

`./out/jwc --lang ko --layout scroll`로 시작하고 **Super+Enter**로 터미널을 세 개 여세요. 세 번째 터미널에서 **Super+I**를 누르면 첫 터미널은 왼쪽을 채우고 나머지 두 터미널은 오른쪽에 위아래로 놓입니다. **Super+K**로 위쪽 터미널을 선택한 뒤 **Super+O**를 누르면 선택한 창이 오른쪽 새 열로 빠져나옵니다.

| 단축키 | 기능 |
| --- | --- |
| Super+H / L | 왼쪽 / 오른쪽 열에서 마지막으로 선택한 창으로 이동 |
| Super+J / K | 같은 열에서 아래 / 위 창으로 이동 |
| Super+Shift+H / L | 왼쪽 / 오른쪽 열과 통째로 자리 바꾸기 |
| Super+Shift+J / K | 바로 아래 / 위 창과 자리 바꾸기 |
| Super+I / Super+Shift+I | 선택한 창을 왼쪽 / 오른쪽 열 맨 아래에 놓기 |
| Super+O / Super+Shift+O | 선택한 창을 오른쪽 / 왼쪽 새 열로 분리 |
| Super+[ / ] | 열 전체의 너비를 줄이기 / 늘리기 |
| Super+오른쪽 버튼 드래그 | 오른쪽으로 끌면 열이 넓어지고 왼쪽으로 끌면 좁아집니다. 버튼을 놓으면 적용하고 Esc를 누르면 취소합니다. |

**Super+←/→**로도 열을 옮겨 다닐 수 있습니다. **Super+↑/↓**는 최대화와 복원에 씁니다. 더 이동할 창이 없으면 그 자리에서 멈춥니다. Super 대신 Ctrl+Alt도 쓸 수 있습니다.

타일 하나를 다른 타일 위로 끌면 두 창만 자리를 바꿉니다. 새 창은 선택한 열 오른쪽에 열립니다. 창을 최소화하거나 위에 고정해도 원래 자리를 기억합니다. 다른 작업 공간으로 창을 보내면 원래 열에서 빠집니다. 최대화하거나 전체 화면으로 바꾼 창은 복원할 때까지 별도 열을 차지합니다. 화면이 낮아지면 제목과 본문이 보이도록 일부 창을 임시로 옆 열에 표시합니다.

## 다른 배치에서 사용하기

자유 배치, 격자, 주 창 배치에서도 **Super+H/J/K/L**로 왼쪽·아래·위·오른쪽의 가까운 창을 선택합니다. **Shift**를 더하면 자리를 바꿉니다. 자유 배치에서는 붙여 둔 방향과 복원할 위치까지 서로 바꿉니다. 최대화하거나 전체 화면인 창은 복원하고, 위에 고정한 창은 고정을 해제한 뒤 자리를 바꾸세요.

## 제어 소켓

`--control`로 연 세션에서 `jwc ctl /path/to/control` 뒤에 명령을 붙입니다. 열 세 개를 열고 마지막 창을 선택한 상태에서 다음 명령을 순서대로 실행해 보세요.

```sh
jwc ctl /path/to/control join left
jwc ctl /path/to/control width 60
jwc ctl /path/to/control focus up
jwc ctl /path/to/control swap down
jwc ctl /path/to/control split right
jwc ctl /path/to/control center
```

`focus`와 `swap`에는 `left`, `right`, `up`, `down`을 쓸 수 있습니다. 기존의 숫자 ID를 쓰는 `focus ID`도 그대로 지원합니다. 스크롤 배치에서는 `join`과 `split` 뒤에 `left`나 `right`를 붙이거나, `center`와 `width 25..100`을 쓸 수 있습니다. 너비는 정수 백분율입니다. 타일을 선택하지 않았다면 새 열의 기본 너비를 바꿉니다.

스크롤 배치에서 `spaces`의 `columns`는 창이 놓인 열 수입니다. `list`의 `column_width`는 각 타일의 열 너비입니다. 최소화하지 않은 타일에는 화면 밖의 창이라도 열 번호 `column`, 행 번호 `row`, 해당 열의 행 수 `rows`가 표시됩니다. 행과 열은 1부터 세며 창을 옮기거나 숨기면 달라집니다. 같은 창을 계속 참조하려면 `id`를 쓰세요.
