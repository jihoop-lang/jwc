# JWC 배경화면

[English](artwork.md) · [생성 프롬프트 원문](artwork.md#generation-prompts)

기본 배경화면은 [궤도](../assets/orbit.png), [플레어](../assets/flare.png), [오로라](../assets/aurora.png), [노을](../assets/dusk.png)입니다. [Jihoop 렌더러](../art/orbit.jhp)가 행성의 고리, 빛나는 원반, 호수에 비치는 오로라와 산 너머 노을을 2560 × 1600 해상도로 그립니다. GPU가 없어도 [빌드 명령](artwork.md)으로 같은 장면을 만들 수 있습니다. ImageMagick 6에서는 `magick` 대신 `convert`를 쓰세요.

물리 해상도가 1280 × 800 이하이면 작은 이미지로 시작합니다. 원본의 네 지점을 평균해 한 픽셀을 만들고, 화면이 커지면 백그라운드에서 원본을 불러옵니다. 직접 선택한 사진은 EXIF 방향 정보에 맞춰 표시합니다.

## 이전 배경화면

설정에서 **사진 선택…**을 열고 배경화면 폴더를 선택하면 이전 작품도 사용할 수 있습니다.

이전 배경화면 네 장은 Jihoop 소스로 그린 2560 × 1600 판화입니다. [능선](../art/ridge.jhp)의 만년설, [등대](../art/beacon.jhp)의 물결, [대지](../art/mesa.jhp)의 사암 지층, [전파](../art/signal.jhp)의 전파 망원경이 각각 다른 공간을 구분합니다. 종이 질감과 RGB 출력은 [공통 모듈](../art/ink.jhp)에 있습니다.

셸은 이미지 비율을 유지하면서 화면 밖으로 나오는 가장자리를 잘라 냅니다. 설정에서 현재 공간의 배경을 바꿀 수 있습니다. 직접 그려 보려면 ImageMagick을 설치하고 [다시 만드는 명령](artwork.md#rebuild-a-print)을 따라 하세요. 문서의 스크린샷과 [영상](jwc.mp4)은 실제 컴포지터에서 캡처했습니다.

이전 배경화면 네 장은 ImageGen이 생성한 원본 그대로 보존했습니다. 예를 들어 `./out/jwc --wallpaper assets/afterglow.png`로 저녁놀을 다시 쓸 수 있습니다.

- [Afterglow](../assets/afterglow.png)
- [High tide](../assets/tide.png)
- [Meadow](../assets/meadow.png)
- [Polar night](../assets/polar.png)
