# jwc 0.3.0

[English](README.md) · [Jihoox 데스크톱](docs/jihoox.ko.md) · [실행 영상](docs/jwc.mp4) · [명령과 설정](docs/guide.ko.md) · [배경화면](docs/artwork.ko.md)

JWC는 Jihoop으로 만든 Linux와 Jihoox용 데스크톱 컴포지터입니다.

**[Jihoox](docs/jihoox.ko.md)** · Jihoox 데스크톱 이미지에서 `jihoox.gui_ko()`를 입력하면 Jem과 시스템 정보가 나란히 열립니다. **Ctrl+G**로 앱을 열고 창을 배치하거나 작업 공간을 전환하세요. [JX64용 JWC](src/jihoox/main.jhp)는 Jihoox 그래픽 API를 사용하며 각 앱을 별도 프로세스로 실행합니다.

**Linux** · 현재 Wayland 세션 안에 JWC를 창으로 열 수 있습니다. `jwc`가 입력, 창 배치, Vulkan 합성을 맡고 별도 프로세스인 `jwc-shell`이 GUI로 바탕화면과 창 장식을 그립니다. 앱을 열어 둔 채로 셸을 바꿀 수 있습니다.

![능선 배경화면이 보이는 JWC 첫 화면](docs/desktop.ko.jpg)

## Linux에서 실행하기

glibc, Vulkan 로더와 드라이버, libxkbcommon과 XKB 키보드 데이터가 필요합니다. 하드웨어 가속과 Mesa의 소프트웨어 드라이버 Lavapipe를 모두 사용할 수 있습니다.

**Linux용 다운로드** · [릴리스](https://github.com/jihoop-lang/jwc/releases)에서 `x86_64-linux` 또는 `aarch64-linux` 파일을 받아 새 디렉터리에 압축을 풀고 그 안에서 `./bin/jwc --lang ko`를 실행하세요. 셸, 글꼴, 배경화면은 함께 옮겨야 합니다. 기본 데스크톱은 컴파일러 없이 실행할 수 있습니다. 신뢰하는 `.jhp` 또는 `.jihoop` 설정과 `.jhp` 플러그인이나 셸을 쓰려면 PATH에 Jihoop을 추가하세요.

**Jihoop으로 설치** · Git과 [Jihoop 0.30.0](https://jihoop-lang.github.io/jihoop/#install) 이상이 있다면 아래 명령으로 `main` 브랜치의 데스크톱을 설치하고 실행할 수 있습니다.

```sh
jihoop install jwc
jihoop tool run jwc
```

**로컬 저장소에서 빌드** · 같은 버전의 Jihoop을 사용하세요. Jihoop Gori 글꼴, 위젯, 아이콘은 [잠금 파일](jihoop.lock)에 고정한 GUI에서 가져옵니다. 저장소 루트에서 아래 명령을 실행하세요.

```sh
jihoop fetch --locked
jihoop build --offline -O3
./out/jwc --lang ko
```

의존성을 받은 뒤 이 저장소에서 설치하려면 `jihoop install . --offline`을 실행하세요. 설치 파일 구성은 [사용 안내](docs/guide.ko.md)를 참고하세요.

기본 실행은 현재 Wayland 세션 안에 빈 데스크톱을 엽니다. 로그인 설정이나 실제 모니터 모드를 건드리지 않습니다.

1. **Super+Enter**를 누르면 PATH에서 [jterm](https://github.com/jihoop-lang/jterm)을 찾아 실행합니다. 다른 프로그램은 왼쪽 위 **jwc**를 누르고 `>jem`처럼 `>` 뒤에 실행 파일 이름을 입력하세요.
2. 창 제목 표시줄을 상단 바의 **02**로 끌어 놓으면 창을 2번 작업 공간으로 보냅니다. **Shift**를 누른 채 놓으면 창과 함께 이동합니다. 오른쪽 위 네 칸 아이콘을 누르면 모든 작업 공간의 미리보기가 펼쳐집니다.
3. **자유 배치**를 누르면 주 창, 격자, 스크롤 배치로 차례로 전환합니다. 배경화면을 오른쪽 클릭하면 해당 공간의 배경과 전환 효과를 설정할 수 있습니다.

![능선, 등대, 대지, 전파 배경화면이 보이는 전체 보기](docs/overview.ko.jpg)

## 자주 쓰는 조작

기본 조합은 **Super**(윈도 키)입니다. 부모 데스크톱이 단축키를 가로채면 **Ctrl+Alt**로 바꾸거나 상단 바를 사용하세요. `Esc`는 열린 메뉴를 닫거나 드래그를 취소합니다.

| 조작 | 기능 |
| --- | --- |
| Super+Space / Enter | 실행기 열기 / 새 터미널 |
| Super+Tab / 1–4 / 휠 | 전체 보기 / 공간 선택 / 앞뒤 공간으로 이동 |
| 전체 보기에서 PgUp / PgDn, 이어서 Enter | 선택한 공간에서 창을 골라 활성화하거나 최소화한 창 복원 |
| Super+Shift+1–4 | 활성 창을 옮기고 함께 이동 |
| Super+PgUp / PgDn / 백틱(&#96;) | 앞 공간 / 뒤 공간 / 직전에 쓰던 공간으로 전환. Shift를 함께 누르면 활성 창도 이동 |
| Alt+Tab / Alt+Shift+Tab | 현재 공간에서 창 전환 |
| Super+T / [ / ] | 배치 순환 / 주 창 또는 선택한 열의 너비를 5%포인트씩 조절 |
| Super+← / → | 스크롤 배치에서 이전·다음 열 선택, 다른 배치에서 왼쪽·오른쪽에 붙이기 |
| Super+↑ / ↓ | 최대화 / 복원 |
| Super+M / F / − / D | 최대화 전환 / 전체 화면 / 최소화 / 바탕화면 보기 |
| Super+G / R | 방향키로 [떠 있는 창 이동 또는 크기 조절](docs/guide.ko.md#키보드로-창-이동과-크기-조절). Enter로 적용, Esc로 취소 |
| Super+P | 창을 타일에서 분리해 위에 고정하거나 고정 해제 |
| Super+W / Q / Shift+Q | 창 메뉴 / 창 닫기 / JWC 세션 종료 |
| Super+, / Super+/ | 설정 / 단축키 도움말 |

실행기에서 `배치 grid`를 입력하거나 창 제목의 단어와 앱 ID를 함께 검색해 보세요. 목록이 길면 **Page Up**과 **Page Down**으로 한 화면씩 이동합니다. [실행기 검색](docs/guide.ko.md#실행기와-앱)

제목 표시줄을 끌면 이동하고, 두 번 클릭하면 최대화합니다. 가장자리와 모서리에서 크기를 바꾸거나 Super를 누른 채 왼쪽·오른쪽 버튼으로 이동·크기 조절을 할 수 있습니다. 자유 배치에서 화면 끝으로 끌면 붙일 위치가 표시됩니다. 타일 배치에서는 다른 창 위로 끌어 순서를 바꿉니다. 제목 표시줄을 오른쪽 클릭하면 현재 공간에 남아서 창만 다른 곳으로 보낼 수도 있습니다.

JWC 화면을 줄이면 자유 배치 창들이 작업 영역 안에 들어오도록 조정됩니다. 화면을 다시 키우면 각 창이 원래 위치와 크기로 돌아갑니다. 작은 화면에서 직접 창을 옮기거나 크기를 바꾸면 새 위치와 크기를 기억합니다.

주 창 배치에서 두 창 사이를 끌면 양쪽 너비를 미리 볼 수 있습니다. 버튼을 놓으면 적용하고 Esc를 누르면 취소합니다. 창을 위에 고정하면 같은 공간의 다른 창들이 남은 자리를 채웁니다. 다른 앱을 전체 화면으로 열면 고정한 창이 가려지고 전체 화면을 닫으면 다시 보입니다.

제목 표시줄을 클릭해 창을 선택한 직후에도 바로 창을 끌어 옮기거나 타일 순서를 바꿀 수 있습니다. 같은 위치를 다시 클릭해 버튼을 놓으면 창을 최대화하거나 원래 크기로 복원합니다.

창을 끌다가 최대화하거나 화면 가장자리에 붙이거나 숨기면 미리보기가 취소됩니다. 이후 버튼을 놓아도 명령을 실행한 결과가 유지됩니다. **Super+D**로 바탕화면을 볼 때도 진행 중인 드래그를 먼저 취소합니다.

상단 바에는 현재 작업 공간의 창이 배치 순서대로 표시됩니다. 제목을 누르면 창을 불러오거나 복원합니다. 활성 창의 제목을 누르면 최소화합니다. 시계를 누르면 달력이 열립니다.

상단 바의 창 제목을 오른쪽 클릭하면 창을 앞으로 가져오지 않고 메뉴를 열 수 있습니다. 최소화한 창의 메뉴에서는 **창 복원**, **창 닫기** 또는 이동할 작업 공간을 선택할 수 있습니다.

### 창을 가로로 스크롤하기

`./out/jwc --lang ko --layout scroll`로 시작하거나 설정에서 **스크롤**을 선택하고 창을 세 개 열어 보세요. 새 창은 선택한 열 오른쪽에 열립니다. 기본 너비에서는 두 창이 나란히 들어가고, 세 번째 창을 열면 기존 창의 너비를 유지한 채 화면이 옆으로 이동합니다.

**Super+←/→** 또는 상단 바의 화살표로 열을 선택하세요. 단축키에 **Shift**를 더하면 열 순서가 바뀝니다. **Super+Shift+휠**로 한 열씩 이동하거나 **Super**를 누른 채 가운데 버튼으로 화면을 끌 수 있습니다. 버튼을 놓으면 적용하고 **Esc**를 누르면 취소합니다. [조작법과 열 너비 설정](docs/guide.ko.md#스크롤-배치)

## 내 데스크톱 만들기

```sh
./out/jwc --lang ko --config examples/studio.jhp
./out/jwc --shell examples/ribbon.jhp
./out/jwc --no-shell -- jterm
```

[Jihoop 설정](examples/studio.jhp)에서 [밝은 리본 셸](examples/ribbon.jhp)과 [창 배치 플러그인](examples/rules.jhp)을 선택합니다. **Super+E**는 Jem, **Super+N**은 jterm, **Super+F8**은 Firefox를 엽니다. 설치한 프로그램에 맞게 실행 경로를 수정하세요. `--control`로 시작한 세션은 상단 바나 제목 표시줄 코드를 수정한 뒤 `jwc ctl /path/to/control reload-shell`로 셸만 교체할 수 있습니다. 열어 둔 앱은 그대로 유지됩니다. 지정한 코드를 실행하므로 신뢰하는 소스를 사용하세요.

[컴포지터 단독 빌드](core/README.ko.md)에는 Canvas와 jway만 필요합니다. 배경화면, 글꼴, GUI 패키지 없이 실행할 수 있습니다. [셸과 플러그인 안내](docs/shell.ko.md)에 Jihoop API, 최소 레이어 클라이언트 예제와 전용 프로토콜 `jwc-shell-v1`을 정리했습니다.

## 내 앱과 연결하기

![Jem과 jterm을 각각 Wayland 클라이언트로 실행한 화면](docs/session.jpg)

인접한 Jem과 jterm 저장소에서 빌드를 마쳤다면 설치된 프로그램을 바꾸지 않고 이번 세션에서만 로컬 빌드를 실행할 수 있습니다.

```sh
PATH="$PWD/../jem/out:$PWD/../jterm/out:$PATH" ./out/jwc --config examples/studio.json
```

**Super+E**로 Jem을 연 다음 **Super+Enter**로 같은 공간에 jterm을 여세요. 아래 명령은 각각 따로 실행할 수 있습니다.

```sh
./out/jwc --check-config examples/studio.json
./out/jwc --config examples/studio.json --overview
./out/jwc -- jem --safe-mode README.ko.md
./out/jwc --lang ko --snapshot out/desktop.bmp --overview
```

셋째 명령은 PATH에 Jem이 있을 때 사용할 수 있습니다. 마지막 명령은 부모 디스플레이 없이 실제 합성 결과를 저장합니다. [설정 예제](examples/studio.json)로 작업 공간의 이름, 배치, 배경, 검색어와 자동 시작 앱을 지정할 수 있습니다. [사용 안내](docs/guide.ko.md)에 외부 앱 연결, 제어 소켓, 별도 디스플레이 출력과 테스트 방법을 정리했습니다.

신뢰하는 [설정 예제](examples/reading.jihoop)를 화면 없이 검사하려면 `./out/jwc --check-config examples/reading.jihoop`을 실행하세요. 이 예제는 읽기 창 64%와 나머지 메모 열 36%가 모두 JWC의 너비 제한 안에 있음을 증명합니다. 컴포지터도 같은 [규칙](src/widths.jihoop)을 씁니다. `jihoop test --offline config/checked layout/widths`로 규칙과 크기 조절 값의 양쪽 극한을 확인할 수 있습니다.

## Linux 지원 범위

- 출력 하나와 키보드·포인터 한 좌석을 지원합니다. 중첩 실행, 오프스크린 캡처, 전용 DRM/KMS 출력이 있습니다. 직접 출력은 격리한 Linux 가상 머신의 `vkms`로 검증했습니다. 물리 모니터와 VT 전환은 검증하지 않았습니다.
- JWC 안에서 실행하는 앱끼리 텍스트를 복사할 수 있습니다. 부모 클립보드와 자동으로 동기화하지 않습니다.
- XWayland, 모니터 핫플러그, 터치, 로그인 세션 관리는 지원하지 않습니다. 실행할 프로그램과 설정은 신뢰할 수 있어야 합니다. 자식 프로세스는 사용자 권한으로 실행됩니다.

코드는 [Apache-2.0](LICENSE)을 따릅니다. [gui](https://github.com/jihoop-lang/gui)에서 가져오는 Jihoop Gori와 Gori Mono는 SIL Open Font License(`assets/OFL.txt`)와 함께 제공합니다. [배경화면](docs/artwork.ko.md)에서 Jihoop 판화 소스와 이전 배경화면을 확인할 수 있습니다.
