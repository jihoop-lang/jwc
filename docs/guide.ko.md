# JWC 사용 안내

[처음으로](../README.ko.md) · [English](guide.md) · [의존성 관련 메모](upstream.ko.md)

빌드한 뒤 `./out/jwc --help`로 전체 명령을 확인하세요. 설치하거나 `jihoop stage`로 옮긴 경우에는 `bin/jwc`를 사용하고 같은 디렉터리 트리의 `assets`와 `wallpapers`를 함께 유지합니다.

## 시작 옵션

- `--demo`는 기본 앱 네 개를 엽니다. `--empty`는 빈 화면으로 시작합니다. `-- COMMAND [ARG...]`는 지정한 앱 하나를 시작합니다. 이 세 가지는 함께 쓸 수 없습니다. `--socket`, `--config` 또는 명령이 없으면 기본 앱을 엽니다.
- `-- COMMAND` 뒤의 각 인수는 그대로 프로그램에 전달합니다. 주 프로그램이 종료되면 JWC도 같은 종료 코드로 끝납니다. `--socket` 또는 `--control`이 있으면 다른 앱을 계속 받을 수 있도록 세션을 유지합니다.
- 초기 크기는 1280×800입니다. `--size 960 600`처럼 지정합니다. 최소 640×400, 각 축 최대 8192입니다. `--workspace 1`부터 `4`까지, `--layout float`, `master`, `grid`로 처음 상태를 정합니다.
- `--overview`와 `--launcher` 중 하나를 선택할 수 있습니다. `--no-motion`은 애니메이션을 끕니다. `--wallpaper FILE`은 처음 표시할 공간에 사용자 이미지를 적용하고 설정에 다섯 번째 배경으로 추가합니다.
- `--lang ko` 또는 `--lang en`이 없으면 `JWC_LANG`, `LC_ALL`, `LC_MESSAGES`, `LANG` 중 첫 번째로 설정된 값을 사용합니다. 한국어 로캘이면 한국어로 표시합니다. 독립 실행 앱에는 `JWC_LANG=ko`를 지정할 수 있습니다.
- `--headless`는 부모 디스플레이 없이 Vulkan으로 합성합니다. `--snapshot FILE`은 같은 방식으로 화면을 한 번 합성해 BMP로 저장하고 종료합니다. 애니메이션은 자동으로 꺼집니다. 제어 소켓, 외부 연결용 소켓, KMS와 함께 쓸 수 없습니다.

```sh
./out/jwc --empty --launcher --size 960 600
./out/jwc --layout grid --workspace 3 --wallpaper assets/tide.png
./out/jwc --snapshot out/focus.bmp -- ./out/jwc --app focus
```

## 실행기와 앱

전체 보기에서 바로 입력하거나 Super+Space로 실행기를 엽니다. 창 제목, 앱 ID, 등록한 앱과 동작을 검색합니다. 방향키와 Tab으로 선택하고 Enter로 실행합니다. `>jem`처럼 입력하면 `>` 뒤 전체를 실행 파일 이름 하나로 사용합니다. 인수가 있는 명령은 설정의 `argv`, `--` 또는 터미널을 사용하세요.

| 독립 실행 명령 | 조작 |
| --- | --- |
| `./out/jwc --app terminal` | jterm 기반 PTY에서 셸을 시작합니다. 프로그램과 인수를 뒤에 지정할 수 있습니다. `--welcome`은 시작 화면을 엽니다. |
| `./out/jwc --app focus` | Space로 시작·일시 정지, R로 초기화, 1·2·3으로 집중 25분과 휴식 5분·15분을 선택합니다. |
| `./out/jwc --app notes` | Ctrl+N을 누르고 입력한 뒤 Enter로 추가합니다. 기존 항목에서 Ctrl+Enter로 완료 표시, Ctrl+Delete로 삭제합니다. |
| `./out/jwc --app sketch` | 1–5로 색상, [와 ]로 굵기를 바꾸고 Ctrl+Z와 Ctrl+Shift+Z로 실행 취소·다시 실행, Ctrl+Delete로 지웁니다. |

이 명령들은 현재 `WAYLAND_DISPLAY`에 연결합니다. JWC 안에서 실행하려면 독이나 실행기, 터미널을 쓰거나 아래 방식으로 별도 소켓을 지정하세요.

## 설정 파일

[예제](../examples/studio.json)는 저장소 루트에서 실행하도록 작성했습니다. 1번에 스케치, 2번에 메모를 열고 `집중 시간`을 검색하면 4번에 타이머를 엽니다.

```sh
./out/jwc --check-config examples/studio.json
./out/jwc --config examples/studio.json --overview
```

`--check-config`는 화면을 열거나 앱을 실행하지 않고 JSON 형식과 값만 검사합니다. 경로가 실제로 실행 가능한지는 실행 시 확인합니다. 설정은 직접 지정한 128 KiB 이하의 일반 파일에서 한 번 읽습니다. 알 수 없는 키와 중복 키는 오류입니다. 설정 화면에서 바꾼 값은 파일에 기록되지 않습니다.

- `workspaces`는 배열 순서대로 최대 4개입니다. 각 객체의 `name`(1–96바이트), `layout`(`float`, `master`, `grid`), `master`(30–75 정수 퍼센트), `wallpaper`(1 저녁놀, 2 푸른 바다, 3 초원, 4 오로라)는 모두 선택 사항입니다.
- `apps`는 최대 16개입니다. `name`(1–96바이트)과 `argv`가 필요합니다. 인수는 첫 실행 파일 이름을 포함해 최대 64개의 문자열이며 각 4096바이트 이하입니다. 첫 항목은 빈 문자열일 수 없습니다. 셸 확장이나 추가 분리는 없습니다. 상대 경로는 JWC를 시작한 작업 디렉터리를 기준으로 합니다.
- `keywords`(1–256바이트), `workspace`(1–4), `autostart`(불리언)는 선택 사항입니다. 작업 공간 지정은 처음 실행한 프로세스의 PID로 연결하므로 GUI 앱을 직접 지정하세요.
- `--demo`, `--empty`, `-- COMMAND`가 자동 시작보다 우선합니다. 등록한 앱은 실행기에 남습니다. `--layout`은 모든 공간의 배치에, `--wallpaper`는 처음 표시할 공간에 우선 적용됩니다.

## 외부 클라이언트와 제어

아래 예제는 같은 셸에서 실행합니다. 두 소켓은 서로 다른 절대 경로여야 합니다. 최대 길이는 107바이트입니다. 제어 소켓은 소유자가 현재 사용자이고 그룹과 타인에게 권한이 없는 디렉터리에 만들어야 합니다.

```sh
dir="$(mktemp -d)"
./out/jwc --headless --demo --socket "$dir/display" --control "$dir/control" &
pid=$!
```

`jwc: WAYLAND_DISPLAY=...`가 출력된 뒤 실행합니다. `wayland-info`는 별도로 설치된 경우에만 필요합니다.

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY="$dir/display" wayland-info
./out/jwc ctl "$dir/control" status
./out/jwc ctl "$dir/control" list
./out/jwc ctl "$dir/control" spaces
./out/jwc ctl "$dir/control" space 2
./out/jwc ctl "$dir/control" layout master
./out/jwc ctl "$dir/control" wallpaper 4
./out/jwc ctl "$dir/control" quit
wait "$pid"
rmdir "$dir"
```

`status`는 출력 크기와 장치, 현재 공간과 활성 창, 패널, 포인터, 전환 상태, 처리 중인 구성 요청 수와 프레임 통계를 JSON으로 반환합니다. `list`는 뒤에서 앞 순서로 창마다 JSON 한 줄을 출력합니다. `frame`은 장식을 포함한 [x, y, 너비, 높이], `size`는 앱이 제출한 [너비, 높이]입니다. `spaces`는 작업 공간마다 한 줄을 출력합니다.

`buffer`는 각 최상위 창의 현재 전송 방식(`shm` 또는 `dmabuf`)입니다. `direct`는 컴포지터가 전달받은 버퍼를 직접 읽는다는 뜻입니다. `copied_bytes`는 마지막 표면 커밋에서 서버가 복사한 바이트 수로 다른 GPU 작업과 출력 전송은 제외합니다. 호환 드라이버에서 `jihoop ci display --offline -O3 -- interop/dma`로 전체 화면, 그리기, 실행 취소 중 직접 가져오기를 확인할 수 있습니다.

`list`에 나온 ID로 `focus ID`, `hide ID`, `close ID`, `send ID N`을 사용할 수 있습니다. `pin ID`로 해당 작업 공간의 다른 창들 위에 고정하고 `unpin ID`로 일반 배치에 돌려놓습니다. 같은 명령을 반복해도 지정한 상태를 유지합니다. `list`의 `pinned` 값으로 확인할 수 있습니다.

`overview`는 전체 보기를 전환합니다. `wallpaper 5`는 사용자 배경을 불러온 경우에만 가능합니다. 첫 `quit`은 각 앱에 종료를 요청해 저장 대화상자를 처리할 기회를 줍니다. Esc로 종료 대기를 취소할 수 있고 다시 `quit`을 보내면 연결을 끊습니다.

## 백엔드와 한계

[jway](https://github.com/jihoop-lang/jway)가 Wayland 서버와 장치 연동을 제공합니다. `wl_compositor` v4, `wl_shm`(ARGB/XRGB8888), `wl_subcompositor`, `xdg_wm_base` v1의 최상위 창과 팝업, `wl_output` v3, `wl_seat` v5, 텍스트 선택과 `zwp_text_input_manager_v3`를 지원합니다. 중첩 실행 시 부모의 조합 중인 글자와 확정된 입력을 전달합니다. 동시 연결 16개, 표면 슬롯 32개와 JWC가 실행한 프로그램 16개로 제한됩니다. 파일 끌어 놓기는 지원하지 않습니다.

실행한 앱마다 JWC의 Wayland 소켓과 세션용 런타임 경로를 전달합니다. 부모의 X11, 상속된 Wayland 소켓, D-Bus 세션과 입력기 관련 환경 변수는 제거합니다. 파일과 다른 프로세스에 대한 접근 권한은 그대로입니다. `--zero-copy`는 호환 드라이버에서 선형 DMA-BUF 가져오기를 요구합니다. 직접 출력에서는 DMA-BUF 스캔아웃도 필요합니다. 일반 공유 메모리 앱은 계속 사용할 수 있습니다.

**직접 출력은 전용 DRM 장치나 임대받은 커넥터에서만 사용하세요.** `--outputs CARD` 또는 `--outputs-fd FD`는 감지를 강제하지 않고 캐시된 커넥터를 조회합니다. 최초 모드 설정 전에는 상태가 미확정일 수 있습니다. `--kms CARD CONNECTOR` 또는 `--kms-fd FD CONNECTOR`는 실제 출력 모드를 바꿉니다. `0`은 커넥터 자동 선택입니다. 전달하는 FD는 0 또는 3 이상입니다. 크기는 모드로 결정합니다. `--input /dev/input/eventN`으로 일반 키보드와 상대 좌표 마우스 장치를 최대 8개까지 명시합니다. 장치를 독점하지 않습니다. 직접 출력 실행기는 US 키 배열을 사용하며 Ctrl+Alt+Backspace로 즉시 종료합니다. 장치 권한 관리, 좌석 전환과 VT 복귀는 외부 세션 관리자가 담당해야 합니다.

## 개발과 확인

```sh
jihoop check --offline
jihoop test --offline --groups
jihoop test --offline --list
jihoop test --offline --show layout/restore
jihoop ci display --offline -O3 -- desktop/menu clients/snapshot
```

`ci display`는 고정된 jway로 테스트 전용 부모를 빌드합니다. `JWAY`로 기존 실행 파일을 지정할 수도 있습니다. `interop/registry`는 wayland-info, `interop/gtk`는 Zenity, `interop/edit`은 Jem(`JEM`으로 실행 파일 지정 가능)이 필요합니다. `virtual/monitor`는 `vkms`가 유일한 DRM 장치인 일회용 게스트에서만 실행합니다. debugfs를 마운트하고 `JWC_VKMS=/dev/dri/card0`을 명시해야 합니다.

영상은 FFmpeg의 libopenh264 인코더를 사용합니다. 출력 파일은 새 경로를 사용하세요. 테스트 전용 화면에서만 입력을 재생합니다.

```sh
jihoop build display --offline -O3
JWAY="$PWD/out/jway" JWC_LANG=ko jihoop run --offline -O3 examples/tour.jhp -- out/demo.mp4
```
