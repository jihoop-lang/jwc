# jwc 단독 빌드

[English](README.md) · [데스크톱 전체 빌드](../README.ko.md) · [셸 프로토콜](../docs/shell.ko.md)

같은 컴포지터 소스를 [Canvas와 jway](project.jhp)의 `main`만으로 빌드하는 별도 매니페스트입니다. GUI, 글꼴 디렉터리, 이미지 디코더, 터미널 에뮬레이터가 없어도 됩니다. Linux, glibc, Vulkan 로더와 드라이버가 필요하고 중첩 실행 시 키보드 입력에는 libxkbcommon과 XKB 데이터가 필요합니다.

Jihoop main으로 저장소 루트에서 다음을 실행합니다.

```sh
jihoop -C core fetch
jihoop -C core build --offline -O3
./core/out/jwc --snapshot core/out/empty.bmp
./core/out/jwc --no-shell -- my-wayland-client
```

`my-wayland-client` 자리에 사용할 앱을 넣으세요. 실행 파일 옆에 `jwc-shell`이 없을 때 인수 없이 실행하면 빈 중첩 화면을 열고 Wayland 소켓 경로를 출력합니다. Super와 마우스 왼쪽 버튼으로 창을 이동하고 오른쪽 버튼으로 크기를 바꿉니다. `--plugin PROGRAM`으로 창 배치 규칙을, `--shell PROGRAM`으로 UI를 지정할 수 있습니다. 이미 컴파일한 프로그램만 사용한다면 실행 시 Jihoop이 필요 없습니다. 기본 셸은 [전체 빌드](../README.ko.md)에서 제공합니다.

두 프로젝트에서 `jihoop fetch`를 실행한 뒤 루트에서 `jihoop ci core --offline -O3`을 실행하세요. 같은 옵션으로 두 진입점을 빌드하고 바이너리를 바이트 단위로 비교합니다. 컴포지터가 GUI에 의존하게 되면 단독 빌드에서 오류가 발생합니다.
