# Little Stay · 짹짹이의 작은 호텔 섬 (web build)

브라우저에서 바로 플레이: https://gns3526.github.io/little-stay-web/

눈 내리는 작은 섬에서 짹짹이와 함께 분홍 호텔을 키우는 아늑한 3D 게임입니다. 번 돈은 얼음 미끄럼틀을 타고 황금 돼지에게 쭉쭉 모이고, 직원을 뽑아 레벨을 올리면 호텔이 알아서 돌아가요. 구경 버튼을 누르면 카메라가 재미있는 장면을 찾아다녀요.

주소 끝에 `?go`를 붙이면 제목 화면 없이 바로 시작합니다. QR 코드가 여는 주소예요.

This repository holds only the built WebGL version of Little Stay (Unity 6, v0.17.0), published so people can play it in the browser. The game's source is kept in a separate project.

The large build files are split into parts under `Build/`, and `index.html` joins them while loading. Phones and computers each get their own data file.

Third-party notices: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)
