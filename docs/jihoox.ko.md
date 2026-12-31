# Jihoox에서 JWC 사용하기

[English](jihoox.md) · [Linux 데스크톱](../README.ko.md) · [Jihoox](https://github.com/jihoop-lang/jihoox)

Jihoox 프롬프트에서 **`jihoox.gui_ko()`**를 입력하세요. 왼쪽에는 Jem이
`/examples/welcome.jihoop`을 열고 오른쪽에는 시스템 정보가 나타납니다.
**Ctrl+G**를 눌렀다가 손을 떼고 **Enter**를 누르면 아래처럼 Jterm 창이
추가됩니다. 각 앱은 별도의 JX64 프로세스에서 실행됩니다.
**`jihoox.gui()`**로 시작하면 메뉴가 영어로 열립니다.

![Jihoox의 JWC에서 함께 실행한 Jem, 시스템 정보, Jterm REPL](jihoox.ko.png)

## 처음 사용하기

1. Jterm의 `jihoop>` 프롬프트에서 `let six = 6`을 입력하고
   다음 줄에 `six * six + six`를 입력하세요. 결과는 `42`입니다.
   **Ctrl+G**에 이어 **M**을 눌러 터미널을 최대화한 뒤 `six * 7`로
   같은 변수를 사용해 보세요. `:quit`를 입력하면 이 REPL이 종료되고
   터미널 창이 닫힙니다.
2. Jem에서 **Ctrl+B**를 누르면 Jihoox 안의 컴파일러가 편집 중인 코드를
   검사합니다. **Ctrl+S**로 저장하고 **Ctrl+K**로 영문과 두벌식 한글
   입력을 전환하세요. Jterm은 **Ctrl+Shift+K**로 전환합니다. 메뉴 언어와
   관계없이 처음에는 영문 입력입니다.
3. **Ctrl+G**를 눌렀다가 손을 뗀 뒤 **Tab**을 눌러 시스템 정보로
   이동하세요. 여기서 **Tab**만 누르면 장치가 표시됩니다. **Space**로
   실시간 갱신을 멈출 수 있습니다. **Ctrl+G**에 이어 **T**를 누르면
   창 배치가 바뀝니다.
4. **Ctrl+G**에 이어 **W**를 누르면 앱에 닫기를 요청합니다. 같은
   순서로 Jem도 닫으세요. 수정한 내용이 있으면 저장 여부를 선택하거나
   취소할 수 있습니다. 빈 데스크톱에서 **Ctrl+G**에 이어 **Q**를
   누르면 프롬프트로 돌아옵니다.

**종료하기 전에 작업을 저장하세요.** 어느 작업 공간이든 창이 남아
있으면 확인 창이 뜹니다. 여기서 **Q**를 한 번 더 누르면 모든 앱이
종료되고 저장하지 않은 내용이 사라집니다. **Enter**나 **Esc**는 취소입니다.
화면이 응답하지 않으면 연결한 키보드의 **Ctrl+Alt+Esc**로 그래픽 세션을
강제 종료할 수 있습니다. Jihoox 기본 볼륨은 RAM에 있으므로 저장한 파일도
전원을 끄면 사라집니다.

## 원하는 구성으로 열기

아래 호출은 Jihoox 프롬프트에서 한 줄씩 실행하세요.
`jihoox.has_desktop()`이 거짓이면 아래에서 설명하는 데스크톱 이미지로
부팅하세요.

```jihoop
jihoox.run("/bin/jwc")
jihoox.launch("/bin/jwc", ["--", "/bin/compass"])
jihoox.launch("/bin/jwc", ["--lang", "ko", "--studio", "/tmp/example.jhp"])
```

첫 줄은 빈 작업 공간을 엽니다. 아래쪽의 **Jem**, **시스템 정보**,
**터미널** 버튼으로 앱을 여세요. 빈 작업 공간에서 **Enter**를 누르거나
앱을 쓰는 중에 **Ctrl+G**에 이어 **Enter**를 누르면 Jterm이 열립니다.
이미지에 `/bin/jterm`이 없으면 안내를 표시하고 다른 앱은 계속 실행됩니다.

두 번째 줄은 Canvas 앱을 실행합니다. 세 번째 줄은 지정한
파일을 Jem으로 열고 옆에 시스템 정보를 배치합니다. 새 파일에
`fn answer() -> i64 = "한글"`을 입력하고 **Ctrl+B**를 눌러 보세요.
문자열에 밑줄이 생기고 JH1008 오류가 표시됩니다. 문자열을 `42`로
바꾸고 다시 검사하세요.

![Jem에서 문자열 반환 타입 오류를 검사한 결과](jihoox-check.ko.png)

```text
jwc [--lang en|ko] [--trace] [--studio [PATH] | -- PROGRAM [ARG...]]
```

언어와 추적 옵션을 먼저 넣고 실행 방식을 선택하세요. `--` 뒤에는
신뢰하는 JX64 창 프로그램과 인수를 지정합니다. 각 인수는 개별 문자열로
그대로 전달됩니다. `--trace`를 켜면 콘솔에 자식 프로세스 ID, 활성 창 변경,
창 크기, 갱신한 영역, 마우스 버튼과 휠 입력, 앱 종료 기록이 남습니다.

## 명령

**jwc**를 누르거나 제목 표시줄 또는 배경화면을 오른쪽 클릭하세요.
키보드로는 **Ctrl+G**를 누른 다음 명령 하나를 선택합니다. 메뉴가
닫혀 있으면 활성 앱이 자기 단축키를 받습니다. **Esc**는 열린 메뉴나
미리보기를 취소합니다.

| Ctrl+G 다음 키 | 동작 |
| --- | --- |
| E / I | Jem / 시스템 정보 열기 |
| Enter | 터미널(Jterm) 열기 |
| Tab / Shift+Tab | 최소화한 창을 포함해 다음 창 / 이전 창으로 이동 |
| 1–4 / Shift+1–4 | 작업 공간 전환 / 활성 창과 함께 이동 |
| T | 현재 공간에서 자유 배치, 주 창, 격자, 스크롤 순으로 전환 |
| ← / → | 주 창 비율이나 스크롤 열 너비를 5%포인트씩 조절 |
| G / R | 방향키로 창 이동 / 크기 조절. 20픽셀씩, Shift와 함께 1픽셀씩 바꾸고 Enter로 적용 |
| P | 타일 위에 창 고정 / 배치로 복귀 |
| M / H | 최대화와 복원 사이 전환 / 최소화 |
| W | 현재 앱에 창 닫기 요청 |
| L | 데스크톱과 새로 여는 앱의 언어 변경 |
| Q | JWC 종료. 창이 남아 있으면 확인 창 열기 |

자유 배치에서는 제목 표시줄을 끌어 창을 옮기거나 화면 가장자리에 붙입니다.
오른쪽 아래 모서리를 끌면 크기가 바뀝니다. 타일을 다른 타일에 끌어 놓으면
자리가 바뀝니다. 주 창 배치에서는 구분선을 끌어 보세요. 마우스 버튼을
놓으면 미리보기가 적용됩니다. 제목 표시줄을 작업 공간 번호에 놓으면
현재 공간에 머문 채 창만 옮깁니다. 상단 바에서 휠을 굴려 공간을
전환하세요. 탭을 누르면 창이 활성화되거나 복원되고, 활성 탭을 누르면
창이 최소화됩니다.

좁은 타일에서는 최대화 버튼을 남기고 나머지 버튼을 메뉴로 옮깁니다.
아주 작은 타일을 키보드로 옮기거나 크기를 조절하면 더 큰 창으로
미리 봅니다. **Esc**를 누르면 타일이 원래 자리에 남습니다.

## 빌드와 검증

x86-64 Linux에 Jihoop 0.30.0 이상, QEMU, OVMF와
[Jihoox 빌드 환경](https://github.com/jihoop-lang/jihoox#boot-from-the-workspace)을
준비하세요. **Jihoox 저장소**에서 잠금 파일에 지정된 패키지를 한 번 받고
데스크톱을 부팅합니다.

```sh
jihoop -C desktop fetch --locked
jihoop build gui --offline -O3
```

`jihoop build desktop --offline -O3`는 QEMU를 실행하지 않고 같은 볼륨을
`out/desktop`에 준비합니다. Jihoox에서 선택 검사
`jihoop test --offline -O3 desktop/boot`를 실행하면 데스크톱 이미지 동작을
검증합니다. 이 빌드는 Jihoox의 데스크톱 잠금 파일에 지정한 JWC 커밋을 씁니다.

로컬 JWC 소스를 직접 빌드하려면 옆에 Jihoox 저장소를 두고 **JWC 저장소**에서
아래 명령을 실행하세요. SDK 경로는 교차 빌드 안에서만 설정합니다.

```sh
jihoop -C ../jihoox build sdk --offline -O3
jihoop fetch --locked
jihoop test --offline -O3 native layout/restore layout/divider
(
  export JIHOOP_LIB="$PWD/../jihoox/out/sdk/lib"
  jihoop build jihoox --offline -O3
  jihoop test --offline -O3 native_image/entry
)
```

결과 파일은 `out/jihoox/jwc`입니다. 빌드 명령 끝에 `-- FILE`을 추가하면
경로를 고를 수 있습니다. 이미지 검사는 JX64 인수 전달 방식, 서비스 권한,
실행 코드 보호를 확인합니다. 데스크톱 번들은
[`jwc.src.jihoox.main.run(argc, argv)`](../src/jihoox/main.jhp)을 호출하고
`/assets/gui`에 Jihoop Gori 글꼴 네 종류와 라이선스를 제공합니다.

## 동작 방식과 범위

- [실행부](../src/jihoox/runtime.jhp)가
  [jihoox.graphics](https://github.com/jihoop-lang/jihoox/blob/main/docs/ko/graphics.md)로
  전경 화면을 엽니다. [셸](../src/jihoox/shell.jhp)은 CPU에서 GUI와
  Canvas로 바뀐 영역을 다시 그리고 커서를 따로 합성합니다. Linux와 Jihoox가
  [창 배치](../src/layout.jhp)와 [너비 제한 검사](../src/widths.jihoop)를 공유합니다.
- Jway가 Jihoox 메시지 채널을 통해 자식 창 최대 여덟 개를 연결합니다.
  각 앱은 자기 내용을 그립니다. 다음 화면을 받는 동안에는 마지막으로
  완성된 화면을 표시합니다. 한 앱이 비정상 종료해도 다른 앱은 계속 실행됩니다.
  앱이 입력을 읽지 않으면 경고를 표시하며 **Ctrl+G**로 다른 창으로
  이동할 수 있습니다.
- 편집기와 터미널이 `/bin/jihoop`을 실행할 수 있도록 JWC, Jem, Jterm은
  `--services all`을 요청합니다. 자식 권한은 부모 권한의 범위 안에서만
  지정합니다. 시스템 정보는 콘솔, 시계, 작업, 파일 서비스를 쓰고 Compass는
  콘솔, 시계, 작업을 씁니다.
- 프레임버퍼 하나를 지원합니다. 최소 해상도는 480 × 320이며 각 변의
  길이는 최대 4096픽셀, 전체 픽셀 수는 최대 4096 × 2160입니다.
  1280 × 800이면 두 앱을 나란히 보기 좋습니다. 휠을 포함한 PS/2 마우스,
  PS/2 및 USB 키보드, COM1의 UTF-8 입력을 지원합니다. USB 마우스는
  아직 지원하지 않습니다. 프레임버퍼가 없으면 프롬프트로 돌아갑니다.
  이 안내의 화면과 입력 동작은 QEMU에서 확인했습니다.
