# 일일 스프라이트 데모

[온라인 데모](https://sigco3111.github.io/daily-sprite-demo/)에서 JRPG·액션 RPG용 캐릭터를 살펴볼 수 있습니다. 현재 새 렌더러로 만든 **은빛 기사** · **마법사** · **모험가**를 제공합니다.

- 한 프레임 128 × 128 px가 기본입니다. 게임용 64 × 64 px도 선택할 수 있습니다. 두 크기 모두 투명 PNG이며 128px은 3D 원본에서 렌더링합니다. 남·남동·동·북동·북·북서·서·남서 여덟 방향을 각각 렌더링하며 좌우 반전을 쓰지 않습니다.
- 대기 4, 걷기 8, 달리기 8, 기본 공격 6, 강공격 7, 마법 시전 6, 회피 5, 피격 3, 쓰러짐 6, 투척 7. 방향당 60프레임, 총 480프레임입니다.
- 캐릭터와 방향을 선택하고, 동작별 버튼으로 동작을 바로 전환합니다. `동작 반복`은 기본으로 켜져 있으며, 끄면 현재 동작이 마지막 프레임에서 멈춥니다. 기본 1배속 또는 2배속을 선택하거나 멈춰 한 프레임씩 확인할 수 있습니다. 데모의 1배속은 이전 데모의 2배속과 같고, 새 2배속은 새 1배속의 두 배입니다. 배포 JSON의 원본 프레임 유지 시간은 바뀌지 않습니다.
- 선택한 해상도와 동작의 시트 PNG, 캐릭터의 타이밍·방향·피벗 메타데이터 JSON, 전체 ZIP, 출처 문서를 내려받을 수 있습니다. ZIP에는 원본 GLB나 원본 모션을 넣지 않습니다.

## 직접 조작

데모에서 **직접 조작**을 선택하면 같은 스프라이트를 작은 연습 공간에서 움직여 볼 수 있습니다.

- PC: 조작 화면을 활성화한 뒤 방향키 또는 WASD로 이동합니다. Shift를 누른 채 달리고, J 또는 Space로 공격합니다.
- 터치: 왼쪽 아날로그 패드를 기울여 8방향으로 이동하고 오른쪽 **공격** 버튼을 누릅니다.
- 두 해상도와 재생 속도를 지원합니다. 이동 방향이나 달리기 속도는 재생 속도와 별개입니다.

## 출처

- 마법사: [Quaternius RPG Character Pack](https://quaternius.com/packs/rpgcharacters.html), CC0. [원작자 배포·라이선스](https://opengameart.org/content/lowpoly-rpg-characters).
- 모험가: [Quaternius Animated Woman Pack](https://quaternius.com/packs/animatedwoman.html), CC0. [원작자 배포·라이선스](https://www.patreon.com/quaternius/posts/free-animated-25029311).

은빛 기사 모델·검·투구와 일부 기본 동작: [Quaternius Animated Knight Pack](https://quaternius.com/packs/knightcharacter.html), CC0. 추가 동작: [Mesh2Motion](https://github.com/scottpetrovic/mesh2motion-app) 및 [KayKit Character Animations](https://kaylousberg.itch.io/kaykit-character-animations), CC0. 자세한 동작별 출처는 ZIP의 `CREDITS.txt`에 있습니다. 화면 글꼴 Noto Sans KR은 SIL Open Font License 1.1에 따르며 고지는 `index.html`에 있습니다.

## 캐릭터 추가

런타임 검수를 마친 캐릭터만 ZIP으로 등록합니다. ZIP에 `sprites.json`, 동작당 PNG 10장, `CREDITS.txt`를 넣습니다. ZIP 자체가 재생 자료이므로 같은 PNG를 따로 올리지 않습니다. ZIP 항목은 압축하지 않는 `STORE` 방식(`zip -0`)으로 만들고 `index.html`의 `catalog`에 이름과 해상도별 상대 경로를 추가합니다. 각 ZIP의 `cellPx`와 실제 시트 크기가 일치해야 합니다. PNG는 방향별 8행, 각 행은 시간순입니다. JSON의 `holdMs`로 프레임 유지 시간을 읽습니다.

Git 이력 전체 용량을 따로 확인하고, 800MB에 가까워지면 예전 묶음을 릴리스 ZIP으로 옮길지 검토합니다. 공개 데모에는 검수된 2D 결과만 둡니다.
