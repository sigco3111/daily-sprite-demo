# 일일 스프라이트 데모

[온라인 데모 열기](https://sigco3111.github.io/daily-sprite-demo/) · [3D → 2D 렌더러](https://github.com/sigco3111/mixamo-pixel-sprites-ko)

리깅된 3D 캐릭터를 8방향 2D 픽셀 스프라이트로 렌더링한 뒤, 브라우저에서 동작을 비교하고 게임용 시트를 내려받는 데모입니다. 기본 **은빛 기사**, **마법사**, **모험가**와 검수·등록을 마친 야간 제작분을 제공합니다. 최신 제작분은 데모의 캐릭터 목록에 표시합니다.

[![공개 데모의 은빛 기사, 128px 기본 해상도와 동작 버튼](demo-preview-desktop.png)](https://sigco3111.github.io/daily-sprite-demo/)

## 데모 사용법

- **스프라이트 보기:** 캐릭터와 방향을 고르고 동작 버튼을 누릅니다. 재생 속도는 **1배속이 기본**, 2배속은 선택입니다. **동작 반복**은 기본으로 켜져 있습니다. 끄면 한 번 재생한 뒤 마지막 프레임에서 멈춥니다. `멈춤`과 `다음 프레임`으로 자세를 비교할 수 있습니다.
- **직접 조작:** PC에서는 조작 화면에 초점을 두고 방향키 또는 WASD로 이동합니다. Shift로 달리기, J 또는 Space로 공격합니다. 모바일에서는 왼쪽 아날로그 패드로 이동하고 오른쪽 `공격` 버튼을 누릅니다. 재생 속도는 애니메이션에만 적용되며, 캐릭터의 이동 속도는 바뀌지 않습니다.
- **다운로드:** `시트 PNG`는 선택한 동작의 8방향 시트입니다. `메타데이터 JSON`은 방향 순서, 피벗, 동작별 프레임 수와 유지 시간을 담습니다. 기본 캐릭터의 `전체 ZIP`에는 선택한 해상도의 시트 10장, `sprites.json`, `CREDITS.txt`가 있습니다. 야간 제작분의 `전체 ZIP`은 128px와 64px가 함께 든 원래 등록 파일입니다. 출처 문서도 따로 내려받을 수 있습니다.

### 모바일 직접 조작

<img src="demo-playground-mobile.png" alt="공개 데모를 모바일 화면으로 열어 아날로그 패드로 은빛 기사를 이동시키는 모습" width="340">

## 렌더링과 시트 구성

1. 리깅된 3D 모델에 원본 동작과 옮겨 적용한 동작을 연결합니다. 캐릭터에 맞춰 무기를 손에 붙이거나 맨손 동작을 사용합니다.
2. 남·남동·동·북동·북·북서·서·남서의 8개 방향을 각각 렌더링합니다. 좌우 반전으로 방향을 대신하지 않습니다. 128px 기본과 64px 게임용은 3D 원본에서 각각 렌더링합니다.
3. 한 행에 한 방향, 열에는 시간순 프레임을 넣고 시트와 JSON을 묶습니다. 방향당 60프레임, 캐릭터와 해상도 조합당 총 `8 × 60 = 480`프레임입니다. 예를 들어 6프레임 기본 공격의 128px 시트는 `768 × 1024px`입니다.

| 동작 | 프레임 수 | 동작 | 프레임 수 |
| --- | ---: | --- | ---: |
| 대기 | 4 | 마법 시전 | 6 |
| 걷기 | 8 | 회피 | 5 |
| 달리기 | 8 | 피격 | 3 |
| 기본 공격 | 6 | 쓰러짐 | 6 |
| 강공격 | 7 | 투척 | 7 |

JSON의 `holdMs`는 원본 프레임 유지 시간입니다. 데모는 표시 배속 `s`에 맞춰 `holdMs / (2 × s)`로 재생합니다. 예를 들어 원본 유지 시간이 160ms라면 데모 1배속은 80ms, 2배속은 40ms입니다. ZIP 안의 타이밍 데이터는 바뀌지 않습니다.

## 로컬 실행 및 팩 추가

설치나 빌드가 필요 없는 정적 사이트입니다. 저장소를 내려받아 그 폴더에서 Python 3으로 실행합니다. ZIP을 상대 경로로 불러오므로 HTML을 직접 열기보다 로컬 서버를 사용합니다.

```sh
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000/`을 엽니다. 기본 캐릭터는 저장소 안의 ZIP을 사용합니다. 야간 제작분을 미리 보거나 내려받으려면 인터넷 연결이 필요합니다.

## 야간 제작분

공개 [게임 에셋 카탈로그](https://sigco3111.github.io/game-asset-catalog/)에 등록된 검수 통과 팩을 데모에 추가합니다. 데모는 등록 저장소에서 정확한 버전의 ZIP을 불러와 선택한 해상도를 표시합니다. 원본 GLB·텍스처·모션은 공개 ZIP에 포함하지 않습니다.

## 확인한 범위

공개 데모 주소에서 캐릭터 3종, 128px·64px 전환, 동작 버튼, 반복과 1배속·2배속 재생, 키보드 조작과 다운로드를 확인했습니다. 아날로그 패드 이동과 공격 버튼은 모바일 화면 및 터치 에뮬레이션으로 확인했습니다. 실제 휴대폰과 게임 엔진에 넣은 뒤의 동작은 이번 확인 범위에 포함하지 않았습니다.

## 출처와 라이선스

- 은빛 기사와 검·투구: [Quaternius Animated Knight Pack](https://quaternius.com/packs/knightcharacter.html), CC0.
- 마법사와 지팡이: [Quaternius RPG Character Pack](https://quaternius.com/packs/rpgcharacters.html), [원작 배포 페이지](https://opengameart.org/content/lowpoly-rpg-characters), CC0.
- 모험가: [Quaternius Animated Woman Pack](https://quaternius.com/packs/animatedwoman.html), [원작자 배포 글](https://www.patreon.com/quaternius/posts/free-animated-25029311), CC0.
- 추가 동작: [Mesh2Motion](https://github.com/scottpetrovic/mesh2motion-app)과 [KayKit Character Animations](https://kaylousberg.itch.io/kaykit-character-animations), CC0. 동작별 출처는 각 ZIP의 `CREDITS.txt`에 있습니다.
- 화면 글꼴 Noto Sans KR은 SIL Open Font License 1.1에 따르며 고지는 `index.html`에 있습니다.
