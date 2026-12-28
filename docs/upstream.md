# Dependency notes · 의존성 관련 메모

[Guide](guide.md) · [사용 안내](guide.ko.md)

JWC builds against the published [jway v1.0.0](https://github.com/jihoop-lang/jway/tree/v1.0.0) in [the lockfile](../jihoop.lock) and Jihoop 0.21.0. These adjustments keep the project buildable with those versions. Revisit them when updating the pins.

JWC는 [잠금 파일](../jihoop.lock)에 고정된 jway v1.0.0과 Jihoop 0.21.0을 사용합니다. 아래 항목은 이 버전에서의 처리 방법과 의존성 업데이트 시 확인할 내용입니다.

## Listener cleanup · 소켓 정리

Open a named server, unlink its socket, create a replacement file at the same path and close the server. `jway/server/mod.jhp` unlinks the name again on close. The replacement should survive. [endpoint.jhp](../src/endpoint.jhp) owns both listeners and calls `way.attach` on a server opened with a null path. It checks the file kind, device and inode before cleanup. A jway release that records and rechecks this identity at bind and close could take over the display listener. Keep `clients/ownership` and `control/lifecycle`.

이름이 있는 서버를 열고 소켓 자리를 다른 파일로 바꾼 뒤 서버를 닫으면 jway가 새 파일까지 지웁니다. JWC는 두 소켓을 직접 관리하고 종류·장치·아이노드를 확인합니다. jway가 바인딩할 때 파일 식별 정보를 보관하고 닫을 때 다시 확인하면 디스플레이 소켓 관리를 돌려줄 수 있습니다.

## Direct keyboard input · 직접 입력

`jway/input/keys.jhp` maps `keys.physical("?", true)` to scan code 53. The direct launcher needs the reverse direction to type a question mark. [direct/input.jhp](../src/direct/input.jhp) builds two small lookup tables from the public mapping once. A `keys.printable(code, shift)` lookup using the same rows would remove the inversion. Check `direct/keyboard` and `direct/repeat`. Key shortcuts and focus remain desktop policy.

직접 출력의 실행기는 키 코드 53과 Shift를 물음표로 변환해야 합니다. 지금은 공개된 순방향 변환으로 표를 한 번 만듭니다. jway가 같은 행 데이터를 사용하는 역변환을 제공하면 이 표를 없앨 수 있습니다.

## Control client · 제어 클라이언트

A listener that stops accepting connections with its queue full can delay `jwc ctl` before its reply timeout begins. `jihoop/lib/libjihoop/socket.jhp` creates a blocking socket in `connect_local`. [control.jhp](../src/control.jhp) enables nonblocking I/O immediately after connecting. A nonblocking connect variant that creates the socket with `SOCK_NONBLOCK` and returns a retryable queue-full error would let one deadline cover connection and response. The compositor itself polls nonblocking peers. See `control/slow`, `control/expiry` and `control/client`.

연결 대기열이 가득 찬 채로 서버가 멈추면 `jwc ctl`의 응답 제한 시간이 시작되기 전 연결 단계에서 기다릴 수 있습니다. 현재는 연결 직후부터 논블로킹 모드입니다. libjihoop에 처음부터 논블로킹으로 연결하고 재시도 가능한 오류를 돌려주는 API가 생기면 연결과 응답에 같은 제한 시간을 적용할 수 있습니다.

## Shutdown and device ownership · 종료와 장치 관리

[direct.jhp](../src/direct.jhp) uses Linux syscall numbers from `libjihoop.numbers` to save and restore the signal mask, receive termination through a pollable signal fd and manage close-on-exec flags on a borrowed DRM fd. A process starting with stdin closed must keep those descriptors out of the child's standard streams. A future `libjihoop.linux` binding for signal masks, signalfd and descriptor flags could replace the raw calls. Check `direct/signals`, `direct/stdio` and `virtual/monitor` in the appropriate environments.

표준 입력이 닫힌 상태에서 시작해도 자식 프로세스의 표준 스트림으로 장치가 전달되지 않아야 합니다. 현재는 공개된 시스템 호출 번호로 신호 마스크와 종료 신호용 fd, 빌린 DRM fd의 실행 시 닫기 플래그를 관리합니다. libjihoop에 해당 바인딩이 추가되면 직접 호출을 대체할 수 있습니다.
