# JWC 사용 안내

[처음으로](../README.ko.md) · [English](guide.md) · [의존성 관련 메모](upstream.ko.md)

빌드한 뒤 `./out/jwc --help`로 전체 명령을 확인하세요. 아래 예제는 소스 저장소에서 실행하는 명령입니다. 릴리스 파일을 받았다면 압축을 푼 디렉터리에서 `./bin/jwc`를 사용하세요.

## 데스크톱 설치와 이동

Jihoop main에서 `jihoop fetch`로 의존성을 받은 뒤 다음 방법으로 데스크톱을 준비할 수 있습니다.

- `jihoop install . --offline`은 현재 저장소에서 데스크톱을 설치하고 `jwc` 명령을 등록합니다. 심볼릭 링크로 실행해도 컴포지터는 실제 실행 파일 옆에서 `jwc-shell`을 찾습니다.
- `jihoop stage --offline --dest out/desktop`은 통째로 옮길 수 있는 디렉터리를 만듭니다. 새 경로를 지정하세요. `./out/desktop/bin/jwc`로 실행할 수 있습니다. `jihoop build desktop --offline`도 같은 경로에 빌드합니다.
- 이동할 때는 `bin/jwc`, `bin/jwc-shell`, `assets/`의 글꼴, `wallpapers/`의 배경화면과 라이선스 파일을 함께 옮기세요. 컴포지터만 필요하다면 [코어 빌드](../core/README.ko.md)를 사용하세요.

## 시작 옵션

- 기본 실행은 창을 열지 않습니다. `--empty`는 설정에 지정한 자동 시작을 건너뜁니다. `-- COMMAND [ARG...]`로 프로그램 하나를 실행할 수 있습니다. 두 옵션을 함께 쓸 수는 없습니다.
- `--no-shell`은 화면 가장자리 여백과 제목 표시줄, 패널을 없앱니다. `--shell`, `--overview`, `--launcher`, `--wallpaper`와 함께 쓸 수 없습니다. 창 장식이 없을 때는 Super를 누른 채 드래그해서 창을 옮기거나 크기를 조절하세요. 같은 디렉터리에 `jwc-shell`이 없는 단독 실행 파일은 기본적으로 이 모드로 시작합니다.
- `--shell PROGRAM`은 셸을, `--plugin PROGRAM`은 독립된 창 배치 플러그인을 선택합니다. 플러그인은 셸 없이도 동작합니다. 각각 실행 파일 또는 신뢰하는 `.jhp` 소스 하나를 받습니다. [셸과 플러그인 안내](shell.ko.md)에 예제가 있습니다.
- `-- COMMAND` 뒤의 각 인수는 그대로 프로그램에 전달합니다. 주 프로그램이 종료되면 JWC도 같은 종료 코드로 끝납니다. `--socket` 또는 `--control`이 있으면 다른 앱을 계속 받을 수 있도록 세션을 유지합니다.
- 초기 크기는 1280×800입니다. `--size 960 600`처럼 지정합니다. 최소 640×400, 각 축 최대 8192입니다. `--workspace 1`부터 `4`까지, `--layout float`, `master`, `grid`, `scroll`로 처음 상태를 정합니다.
- `--overview`와 `--launcher` 중 하나를 선택할 수 있습니다. `--no-motion`은 애니메이션을 끕니다. `--wallpaper FILE`은 처음 표시할 공간에 사용자 이미지를 적용하고 설정에 다섯 번째 배경으로 추가합니다.
- `--lang ko` 또는 `--lang en`이 없으면 `JWC_LANG`, `LC_ALL`, `LC_MESSAGES`, `LANG` 중 첫 번째로 설정된 값을 사용합니다. 한국어 로캘이면 데스크톱 셸을 한국어로 표시합니다. 앱은 각자 언어를 선택합니다.
- `--headless`는 부모 디스플레이 없이 Vulkan으로 합성합니다. `--snapshot FILE`은 같은 방식으로 화면을 한 번 합성해 BMP로 저장하고 종료합니다. 애니메이션은 자동으로 꺼집니다. 제어 소켓, 외부 연결용 소켓, KMS와 함께 쓸 수 없습니다. 대상 디렉터리를 먼저 만들어 두세요. 파일 이름이 255바이트여도 이미지를 모두 쓰고 닫은 뒤에만 기존 파일을 교체합니다.

```sh
./out/jwc --empty --launcher --size 960 600
./out/jwc --layout grid --workspace 3 --wallpaper assets/tide.png
./out/jwc --snapshot out/desktop.bmp --overview
```

## 전체 보기에서 창 찾기

**Super+Tab**이나 **Ctrl+Alt+Tab**으로 전체 보기를 여세요. 방향키나 Tab, Shift+Tab으로 작업 공간을 고릅니다. **PgDn**을 누르면 첫 번째 창부터, **PgUp**을 누르면 마지막 창부터 미리보기를 차례로 살펴볼 수 있습니다. 최소화한 창도 포함됩니다. Home과 End는 각각 첫 번째 창과 마지막 창을 선택합니다. 미리보기가 작을 때는 화면 위쪽에서 선택한 창의 제목을 확인하세요.

**Enter**를 누르면 선택한 창이 활성화됩니다. 최소화한 창은 복원되고, 스크롤 배치에서 화면 밖에 있던 창은 해당 열이 보이도록 이동합니다. 다른 공간을 고르면 창 선택이 해제됩니다. 선택한 창이 없을 때 Enter를 누르면 해당 작업 공간으로 전환합니다. **1–4**로 바로 전환하거나 **Esc**로 활성 창과 스크롤 위치를 유지한 채 전체 보기를 닫을 수 있습니다.

## 실행기와 앱

전체 보기에서 바로 입력하거나 Super+Space로 실행기를 엽니다. 전체 보기에서 입력을 시작하면 첫 글자와 조합 중인 한글이 실행기로 이어집니다. 단어 순서와 대소문자에 관계없이 입력한 단어가 모두 포함된 항목을 찾습니다.

- 창을 찾을 때는 제목과 앱 ID의 단어를 함께 입력할 수 있습니다. 제목 표시줄에서 잘린 부분도 검색하며 다른 작업 공간에서 최소화한 창도 찾습니다.
- 등록한 앱은 이름과 키워드를 조합해 찾습니다. 검색 결과에 열린 창과 등록한 앱이 함께 있으면 열린 창이 먼저 나옵니다.
- 바탕화면 동작을 찾으려면 `배치 grid`나 `layout grid`를 입력해 보세요. 화면 언어와 관계없이 한국어와 영어 이름을 모두 검색합니다.

위아래 방향키나 Tab으로 결과를 고릅니다. Page Up과 Page Down은 한 화면씩 이동하고 첫 항목과 마지막 항목에서 멈춥니다. Enter를 누르면 실행합니다.

검색어를 편집할 때 Ctrl+← 또는 Ctrl+→로 단어 단위로 이동합니다. Shift를 함께 누르면 선택할 수 있습니다. Ctrl+Backspace와 Ctrl+Delete로 앞뒤 단어 경계까지 지웁니다. 단어를 두 번 클릭해 선택한 뒤 드래그하면 단어 단위로 선택이 늘어납니다. 세 번 클릭하면 검색어 전체가 선택됩니다.

`>jem`처럼 입력하면 `>` 뒤 전체를 실행 파일 이름 하나로 사용합니다. 이름 안의 공백도 그대로 유지합니다. 인수가 있는 명령은 설정의 `argv`, `--` 또는 터미널을 사용하세요.

다른 Wayland 데스크톱 안에서 실행할 때 실행기는 바깥 데스크톱의 클립보드를 사용합니다. Shift+← 또는 Shift+→로 검색어 일부를 선택하세요. Ctrl+C 또는 Ctrl+Insert로 복사하고 Ctrl+X 또는 Shift+Delete로 잘라냅니다. 붙여넣기는 Ctrl+V 또는 Shift+Insert입니다. JWC에서 실행한 앱끼리는 별도의 클립보드를 공유합니다.

글자를 조합하거나 클립보드 내용을 기다리는 동안에는 이전 검색 결과가 그대로 보입니다. 이때 Enter를 누르거나 결과를 클릭해도 실행되지 않습니다. 새 검색어가 나타나면 Enter를 누르거나 결과를 클릭하세요.

상단 바의 창 제목을 오른쪽 클릭하면 해당 창의 메뉴가 열립니다. 방향키나 Tab으로 항목을 고르고 Enter로 실행하세요. **1~4**를 누르면 현재 공간에 머무르면서 창만 다른 공간으로 보냅니다. **Esc**로 닫으면 활성 창과 최소화 상태가 유지됩니다. 다른 창이 활성화되어 있어도 메뉴에 표시된 단축키는 메뉴 제목에 적힌 창에 적용됩니다. 최소화한 창은 **Enter**로 이전 크기 그대로 복원하거나 **Super+Q**로 닫기를 요청할 수 있습니다.

**Super+Enter**는 PATH에서 `jterm`을 찾아 실행합니다. 상단 바에는 현재 작업 공간에 열린 창이 표시됩니다. 제목을 눌러 창을 활성화하거나 최소화할 수 있습니다. 공간에 창이 많으면 `+N`을 눌러 전체 보기를 여세요.

**Super+PgUp**과 **Super+PgDn**으로 네 작업 공간을 번호 순서대로 오갈 수 있습니다. **Super+&#96;**(미국식 자판에서 Esc 아래의 백틱 키)를 누르면 직전에 쓰던 공간으로 돌아갑니다. 다시 누르면 두 공간을 번갈아 전환합니다. 이 단축키들에 **Shift**를 더하면 활성 창도 함께 이동합니다.

바탕화면을 오른쪽 클릭하거나 **Super+,**를 누르면 설정이 열립니다. Tab과 Shift+Tab은 배치를 바꿉니다. 대괄호 키는 스크롤 배치에서 열 너비를, 다른 배치에서는 주 창 너비를 조절합니다. Space는 전환 효과를 켜거나 끕니다.

## 배경화면 바꾸기

**Super+,** 로 설정을 엽니다. **바탕화면 편집**을 누르거나 **E** 키를 누르면 위젯과 표시줄, 독을 배치할 수 있습니다. **F5**는 사용 중인 테마를 다시 읽습니다. 테마 경로, 바로 가기, 배경 전환 효과는 [데스크톱 테마와 위젯](themes.ko.md)을 참고하세요.

설정에서 **사진 선택…**을 누르거나 **O** 키를 누르세요. 폴더를 열고 사진을 클릭하면 현재 작업 공간에 바로 적용됩니다. **기본 배경**을 누르면 이전 배경화면을 포함한 내장 이미지가 표시됩니다. 경로를 입력하거나 붙여넣고 **Enter**를 눌러도 됩니다. 상대 경로는 표시된 폴더를 기준으로 하며 `~/`는 홈 폴더를 가리킵니다. **Esc**로 취소할 수 있습니다.

설정의 **1~4**는 기본 배경이고 **5**는 해당 공간에서 마지막으로 고른 사진입니다. 고른 사진이 없으면 `--wallpaper`로 지정한 이미지를 5번으로 사용할 수 있습니다. 셸을 다시 불러오면 원본 파일을 다시 읽습니다. 선택은 JWC 세션을 종료할 때까지 유지됩니다.

## 키보드로 창 이동과 크기 조절

떠 있는 활성 창을 옮기려면 **Super+G**, 크기를 바꾸려면 **Super+R**을 누르세요. 단축키를 누른 뒤에는 Super를 놓아도 됩니다. Super 대신 **Ctrl+Alt**를 사용할 수도 있습니다. 설정에 같은 단축키를 등록했다면 해당 앱이 먼저 실행됩니다.

1. 방향키를 누르면 논리 픽셀 기준으로 한 번에 16픽셀씩 움직입니다. **Shift**를 누른 채로 조절하면 1픽셀씩 움직입니다. 크기를 바꿀 때는 왼쪽 위 모서리를 고정한 채 오른쪽이나 아래쪽 가장자리를 움직입니다.
2. **Tab**으로 같은 미리보기에서 이동과 크기 조절을 전환하세요. 화면 아래에 창 위치나 앱 영역 크기가 표시됩니다. 창은 작업 영역 안에서 움직이며 앱이 지정한 크기 제한을 따릅니다.
3. **Enter**로 두 변경 사항을 한 번에 적용하거나 **Esc**로 취소하세요. 클릭하거나 포커스를 잃어도 미리보기가 취소됩니다.

타일로 배치된 창은 먼저 **Super+P**로 타일 위에 고정하세요. 화면 가장자리에 붙인 창, 최대화한 창이나 전체 화면 창은 **Super+↓**로 먼저 복원하세요.

## 스크롤 배치

`./out/jwc --lang ko --layout scroll`로 시작하세요. 실행 중에는 설정에서 **스크롤**을 선택하거나 실행기에서 **스크롤 배치**를 검색하세요. 제어 소켓을 사용한다면 `jwc ctl /path/to/control layout scroll`로 현재 작업 공간의 배치를 바꿀 수 있습니다.

처음에는 각 창이 한 열의 높이를 채웁니다. **Super+Enter**로 터미널을 세 개 열어 보세요. 첫 창은 가운데에, 두 번째 창은 첫 창 옆에 놓입니다. 세 번째 창을 열면 첫 창은 화면 왼쪽 밖으로 이동합니다. 새 열은 선택한 열 오른쪽에 생기며 기존 열의 너비는 그대로입니다. 고정 창과 대화상자는 열 위에 떠 있습니다.

**Super+I**로 세 번째 창을 두 번째 창 아래에 놓아 보세요. **Super+J/K**로 두 창을 오가고 **Super+O**로 다시 분리하세요. [한 열에 여러 창 놓기, 방향별 창 선택과 제어 명령](columns.ko.md)

| 입력 | 동작 |
| --- | --- |
| Super+←/→ 또는 Super+H/L | 이전·다음 열로 이동합니다. 양 끝에서는 멈춥니다. |
| Super+Shift+←/→ 또는 Super+Shift+H/L | 선택한 열과 옆 열의 순서를 바꿉니다. |
| Super+C | 양 끝을 넘지 않는 범위에서 선택한 열을 가운데로 옮깁니다. |
| Super+[ 또는 Super+] | 선택한 열의 너비를 5%포인트씩 줄이거나 늘립니다. |
| Super+Shift+휠 또는 Super+가로 휠 | 한 열씩 이동합니다. Super+세로 휠은 작업 공간을 전환합니다. |
| Super+가운데 버튼 드래그 | 가로로 스크롤합니다. 버튼을 놓으면 적용하고 Esc를 누르면 취소합니다. |

**Super**를 누른 채 휠을 여러 칸 돌리면 그만큼 작업 공간이나 열을 이동합니다. 한 칸에 못 미치는 움직임은 다음 입력에 더해지고 Super를 놓으면 초기화됩니다.

작업 공간마다 스크롤 위치를 기억합니다. 상단 바의 화살표로도 옆 열로 이동할 수 있습니다. 상단 바의 제목, 실행기 검색 결과, 전체 보기의 미리보기에서 창을 고르면 해당 열이 온전히 보이도록 화면이 이동합니다. **Alt+Tab**은 최소화한 창까지 포함하고 마지막 창에서 처음으로 돌아옵니다.

한 열에 있는 창은 모두 너비가 같습니다. 열 너비는 창 사이 간격을 포함한 작업 영역의 비율입니다. 타일을 선택하지 않은 상태에서 조절하면 앞으로 열릴 창의 기본 너비를 바꿉니다. 다른 작업 공간으로 창을 보내면 열 너비를 유지하고, 다른 열에 창을 합치면 그 열의 너비에 맞춥니다. 창을 자유 배치로 전환해 한쪽에 붙이려면 제목 표시줄 메뉴에서 **왼쪽에 배치** 또는 **오른쪽에 배치**를 고르세요.

## 다른 작업 공간으로 창 보내기

창 제목 표시줄을 상단 바의 작업 공간 번호로 끌어 보세요. **Super**를 누른 채 마우스 왼쪽 버튼으로 창 안을 끌어도 됩니다. 목적지 번호가 강조되면 버튼을 놓아 창만 보내거나 **Shift**를 누른 채 놓아 창과 함께 이동하세요. 자유 배치의 창뿐 아니라 타일이나 스크롤 배치의 열도 옮길 수 있습니다.

**Esc**를 누르거나 현재 작업 공간 번호에 놓으면 원래 배치를 유지합니다. 번호에서 벗어나면 화면 끝에 붙이거나 다른 타일과 자리를 바꿀 수 있습니다. 다른 창의 위치를 먼저 확인하려면 **Super+Tab**을 누르고 창 미리보기를 원하는 작업 공간으로 끌어 놓으세요.

## 설정 파일

[예제 설정](../examples/studio.json)은 PATH의 Jem, jterm, Firefox를 실행기에 등록합니다. 자동으로 시작하는 앱은 없습니다. 설치한 프로그램에 맞춰 `argv`를 바꾸세요.

```sh
./out/jwc --check-config examples/studio.json
./out/jwc --config examples/studio.json --overview
```

`--config`와 `--check-config`는 JSON 파일을 읽거나, 이름이 `.jhp`로 끝나면 **지정한 Jihoop 코드를 실행**합니다. 신뢰하는 소스만 사용하세요. [Jihoop 설정 예제](../examples/studio.jhp)는 셸과 플러그인도 지정합니다. 검사할 때는 설정값까지만 확인하고 디스플레이를 열거나 등록한 앱, 셸, 플러그인을 시작하지 않습니다. 경로가 실제로 실행 가능한지는 실행 시 확인합니다. JSON 파일이나 설정 프로그램의 출력은 최대 128 KiB입니다. 알 수 없는 키와 중복 키는 오류입니다. 설정 화면에서 바꾼 값은 파일에 기록되지 않습니다.

- `workspaces`는 배열 순서대로 최대 4개입니다. 각 객체의 `name`(1–96바이트), `layout`(`float`, `master`, `grid`, `scroll`), `master`(30–75%), `column_width`(25–100%, 기본 50), `wallpaper`(1 능선, 2 등대, 3 대지, 4 전파)는 모두 선택 사항입니다. 두 너비는 정수로 지정합니다. 예제의 4번 작업 공간은 열 너비가 60%인 스크롤 배치입니다. Jihoop에서는 `jwc.workspace("Other", jwc.Scroll)`로 만든 공간에 `other.column_width = 60`을 설정합니다.
- `apps`는 최대 16개입니다. `name`(1–96바이트)과 `argv`가 필요합니다. 인수는 첫 실행 파일 이름을 포함해 최대 64개의 문자열이며 각 4096바이트 이하입니다. 첫 항목은 빈 문자열일 수 없습니다. 셸 확장이나 추가 분리는 없습니다. 상대 경로는 JWC를 시작한 작업 디렉터리를 기준으로 합니다.
- `keywords`(1–256바이트), `workspace`(1–4), `autostart`(불리언), `key`(Shift 없이 누르는 `n`, `F8` 같은 키 하나)는 선택 사항입니다. Super와 지정한 키를 누르면 앱이 실행됩니다. 지정한 단축키가 기본 단축키보다 우선합니다. 중복 키, 조합용 키, Escape는 지정할 수 없습니다. 작업 공간 지정은 처음 실행한 프로세스의 PID로 연결하므로 GUI 앱을 직접 지정하세요.
- 최상위 `shell`과 `plugin`에 각각 프로그램을 지정합니다. 경로 앞뒤에 공백을 넣으면 그 공백도 경로의 일부로 사용합니다. 명령줄에서 지정한 값이 우선하며 `--no-shell`은 설정한 셸도 비활성화합니다.
- `--empty`, `-- COMMAND`가 자동 시작보다 우선합니다. 등록한 앱은 실행기에 남습니다. `--layout`은 모든 공간의 배치에, `--wallpaper`는 처음 표시할 공간에 우선 적용됩니다.

## 외부 클라이언트와 제어

아래 예제는 같은 셸에서 실행합니다. 두 소켓은 서로 다른 절대 경로여야 합니다. 최대 길이는 107바이트입니다. 제어 소켓은 소유자가 현재 사용자이고 그룹과 타인에게 권한이 없는 디렉터리에 만들어야 합니다.

```sh
dir="$(mktemp -d)"
./out/jwc --headless --socket "$dir/display" --control "$dir/control" &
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
./out/jwc ctl "$dir/control" reload-shell
./out/jwc ctl "$dir/control" quit
wait "$pid"
rmdir "$dir"
```

`status`는 출력 크기와 장치, 현재 공간과 활성 창, 패널, 포인터, 전환 상태, 처리 중인 구성 요청 수와 프레임 통계를 JSON으로 반환합니다. `list`는 뒤에서 앞 순서로 창마다 JSON 한 줄을 출력합니다. `frame`은 장식을 포함한 [x, y, 너비, 높이], `size`는 앱이 제출한 [너비, 높이]입니다. `spaces`는 작업 공간마다 한 줄을 출력합니다.

`space N`으로 작업 공간을 지정하거나 `space prev`와 `space next`로 앞뒤 공간으로 이동하세요. `space back`은 직전에 쓰던 공간으로 돌아갑니다. 이 공간은 `status`의 `previous_space`에 표시됩니다. 처음 전환하기 전에는 값이 0이고 `space back`을 실행해도 변화가 없습니다. 같은 공간 안에서 활성 창이 바뀌어도 이 값은 유지됩니다.

스크롤 배치에서 `spaces`의 `column_width`는 새 열의 기본 너비이고 `offset`은 논리 픽셀 단위의 가로 스크롤 위치입니다. `list`의 `column_width`는 각 열의 너비를 퍼센트로 표시합니다. 화면 밖에 있는 창은 x 좌표가 음수이거나 출력 너비보다 클 수 있습니다. `hidden`은 최소화한 창에만 참입니다.

`buffer`는 각 최상위 창의 현재 전송 방식(`shm` 또는 `dmabuf`)입니다. `direct`는 컴포지터가 전달받은 버퍼를 직접 읽는다는 뜻입니다. `copied_bytes`는 마지막 표면 커밋에서 서버가 복사한 바이트 수로 다른 GPU 작업과 출력 전송은 제외합니다. 호환 드라이버에서 `jihoop ci display --offline -O3 -- interop/dma`로 클라이언트가 전체 화면으로 전환하고 버퍼를 교체하는 동안에도 직접 읽는지 확인할 수 있습니다.

`list`에 나온 ID로 `focus ID`, `hide ID`, `close ID`, `send ID N`을 사용할 수 있습니다. `pin ID`로 해당 작업 공간의 다른 창들 위에 고정하고 `unpin ID`로 일반 배치에 돌려놓습니다. 같은 명령을 반복해도 지정한 상태를 유지합니다. `list`의 `pinned` 값으로 확인할 수 있습니다.

앱이 대화상자의 부모 창을 지정하면 `list`의 `transient_for`에 부모 창의 ID가 표시됩니다. 독립된 창은 0입니다. 부모 창이 전체 화면이어도 대화상자는 그 위에 뜹니다. 부모 창을 다른 작업 공간으로 보내면 같은 공간의 대화상자도 함께 이동합니다. 최소화 상태는 유지되며 따로 옮겨 둔 대화상자는 그 자리에 남습니다. 부모 창을 닫으면 그 위의 부모 창이 대화상자를 이어받습니다. 더 이상 부모 창이 없고 고정하지 않은 대화상자는 작업 공간의 일반 배치로 돌아갑니다.

`overview`는 전체 보기를 전환합니다. `wallpaper 5`는 사용자 배경을 불러온 경우에만 가능합니다. `reload-shell`은 비동기로 셸 교체를 시작합니다. `status`의 `shell_pending`, `shell_pid`, `shell_serial`, `insets`(왼쪽, 위, 오른쪽, 아래), `title_height`, `plugin_pid`, `plugin_pending`으로 진행 상황을 확인하세요. PID가 0이면 해당 프로세스가 없습니다. 첫 `quit`은 각 앱에 종료를 요청해 저장 대화상자를 처리할 기회를 줍니다. Esc로 종료 대기를 취소할 수 있고 다시 `quit`을 보내면 연결을 끊습니다.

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
jihoop test --offline layout/scroll layout/viewport layout/columns columns control/columns
jihoop ci display --offline -O3 -- desktop/scroll desktop/pan desktop/scroll_drag desktop/scroll_overview
jihoop ci display --offline -O3 -- desktop/stack desktop/stack_ctl desktop/spatial desktop/column_resize desktop/stack_drop
jihoop ci display --offline -O3 -- desktop/menu desktop/tasks desktop/task_menu desktop/task_hidden
jihoop ci display --offline -O3 -- shell/profile shell/restart shell/reload
```

`ci display`는 캐시된 jway로 테스트 전용 부모를 빌드합니다. `JWAY`로 기존 실행 파일을 지정할 수도 있습니다. `interop/registry`는 wayland-info, `interop/gtk`는 Zenity, `interop/edit`은 Jem(`JEM`으로 실행 파일 지정 가능)이 필요합니다.

GTK 3(`libgtk-3.so.0`)이 설치돼 있다면 `jihoop ci display --offline -O3 -- interop/dialog interop/reparent interop/scroll_dialog interop/disconnect`를 실행하세요. 앞의 두 테스트는 대화상자를 열기 전후에 부모 창을 지정합니다. 세 번째 테스트는 대화상자를 열면 화면 밖의 문서도 함께 나타나는지 확인합니다. 마지막 테스트는 창 크기를 바꾸는 도중 GTK 앱이 종료돼도 다른 앱이 계속 입력을 받고 새 프레임을 그리는지 확인합니다.

`virtual/monitor`는 `vkms`가 유일한 DRM 장치인 일회용 게스트에서만 실행합니다. debugfs를 마운트하고 `JWC_VKMS=/dev/dri/card0`을 명시해야 합니다.

인접한 저장소에서 빌드한 Jem의 파일 저장과 jterm 단축키를 확인하려면 JWC 저장소에서 다음 명령을 실행하세요. 터미널 검사는 jterm 안에서 `/usr/bin/cat`을 실행하고 EOF를 보내 종료합니다.

```sh
PATH="$PWD/../jem/out:$PWD/../jterm/out:$PATH" jihoop ci display --offline -O3 -- interop/edit interop/terminal
```

영상은 FFmpeg의 libopenh264 인코더를 사용합니다. 출력 파일은 새 경로를 사용하세요. 테스트 전용 화면에서만 입력을 재생합니다.

```sh
jihoop build display --offline -O3
JWAY="$PWD/out/jway" JWC_LANG=ko jihoop run --offline -O3 examples/tour.jhp -- out/tour.mp4
```
