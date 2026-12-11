# 메이플 런 (MAPLE RUN) 한글판

[nanha0130/maple-run-fable](https://github.com/nanha0130/maple-run-fable)의 비공식 한글화입니다. 화면 문구, 안내, 오류 메시지, 러너 만들기 패널을 한국어로 옮겼습니다. 일본풍 간판과 한자 장식은 게임 분위기를 위해 원문 그대로 두었습니다.

**플레이:** https://sigco3111.github.io/maple-run-fable-ko/ (데스크톱 Chrome/Edge, Safari 26 이상, WebGPU 필요)

## 목차

- [한글화 내용](#한글화-내용)
- [조작과 스크린샷](#조작과-스크린샷)
- [실행](#실행)
- [거리와 속도 곡선](#거리와-속도-곡선)
- [검증 범위와 한계](#검증-범위와-한계)
- [크레딧과 원문](#크레딧과-원문)

## 한글화 내용
- 타이틀, 러너 선택 카드, 조작 안내, HUD, 일시정지, 게임 오버 화면
- 파워업 이름과 알림, 역장 경고, 부스트 알림
- "나만의 러너" 패널(사진 업로드, API 키, 진행 상태, 오류 메시지)
- 한글 폰트(Noto Sans KR / Noto Serif KR) 추가, 숫자 표기는 ko-KR

## 조작과 스크린샷

좌우 방향키 또는 A/D로 선로를 바꿉니다. 위 방향키·W·스페이스는 점프, 아래 방향키·S는 구르기입니다. P 또는 Esc로 일시정지하고 M으로 음소거합니다. 터치에서는 밀어서 선로를 바꾸고 탭으로 점프합니다.

![한국어판 타이틀 실행 화면](docs/title.jpg)

## 실행
```
npm install
npm run dev
npm run build
```

## 거리와 속도 곡선

[`src/course.js`](src/course.js)에서 기본 진행 속도는 `13.5 + min(13.5, 거리 × 0.0042)`입니다. 1,000m에서 17.7m/s, 약 3,214.3m부터 기본 최고 속도는 27m/s입니다. 이 곡선은 기본 속도이며 파워업까지 포함한 모든 순간의 속도 상한은 아닙니다. 같은 파일은 열차까지의 거리도 따져, 전방 150m보다 먼 차량에는 세부 묘사 대신 차체만 표시하는 기준을 둡니다.

## 검증 범위와 한계

- README 보강 시 `speedAt` 함수의 시작값·1,000m 값·상한과 파일 구문을 확인했습니다. 위 이미지는 기존 한글판 타이틀 캡처입니다.
- 이번에 전체 주행, 장치별 WebGPU 성능, 선택형 러너 생성 과정은 검증하지 않았습니다.

## 크레딧과 원문

원작과 라이선스 표기는 아래 원문과 [LICENSE](LICENSE)를 참고하세요.

<details>
<summary>영문 원본 README와 기존 한글판 크레딧</summary>


# MAPLE RUN

**Play it: https://maple-run-fable.vercel.app** (desktop Chrome or Edge, Safari 26+)

A three-track endless runner down a country railway in peak maple season, built with Claude Fable 5.2.

Every runner, and the station master chasing them, is a PINOC Gaussian-splat character driven by PINOC motion clips.
Everything else (trees, track, station, bridge, textures, music) is generated in code at boot.

```
npm install
npm run dev        # http://localhost:5182   (needs WebGPU: desktop Chrome / Edge, Safari 26+)
npm run build      # static build in dist/
```

**Controls:** ←/→ or A/D switch track · ↑/W/Space jump · ↓/S roll (in the air: drop fast and roll on landing) ·
P/Esc pause · M mute. Touch: swipe, tap to jump. On the title screen ←/→ picks a runner, Enter starts.

## What's in the run

- **Barriers** (yellow/black): jump. **Gates** (red/white arm): roll under.
- **Parked trains** (maroon): change track, or take a wooden **ramp** onto the roofs.
- **Oncoming trains** (green, headlights, horn): they move toward you.
- **Roof runs**: all three tracks blocked, two ramps up.
- **Golden leaves** score 10 × multiplier. The multiplier rises every 1000 m.
- **Power-ups:** wind ride (fly above everything for 7 s) · leaf magnet · double score · charm (absorbs one crash).
- Clip the side of a train and you stumble; the station master closes in for 7 s. Stumble again and he catches you.
- Four biomes on an 840 m loop: maple tunnel, harvest paddies with torii, a timber station, a vermilion truss bridge.

## Code map

| file | what |
|---|---|
| `src/main.js` | boot, runner physics and collision, station master, cameras, input, autopilot |
| `src/course.js` | pattern generator (blocks that always leave a way through), trains, leaves, power-ups |
| `src/world.js` | 40 m scenery chunks for the four biomes, maples, sky dome, ridges, river |
| `src/props.js` | train car from `train.glb` (two liveries), barrier, gate, ramp, leaf and power-up meshes |
| `src/stage.js` | scene, lights, fog, post (ACES, bloom, vignette), chunk ring |
| `src/art.js` | every texture, painted on a canvas |
| `src/gfx.js` | geometry accumulator, materials, small maths |
| `src/actors.js` | splat characters and the clip table |
| `src/pinoc.js` | photo to character through the Viggle API (player's own key), local storage of the result |
| `src/fx.js` | tumbling leaves and bursts |
| `src/audio.js` | synthesised music and effects |
| `src/ui.js`, `src/style.css` | title, HUD, pause, game over |

## Debug

`?debug` exposes `G` (state, `G.step(n)` fast-forwards n frames, `G.grant('wind')`, `G.course.train(lane, s, cars, moving)` …)
and is silent unless `&sound` is added. `?auto` runs the autopilot, `?go` skips the title, `?seed=N` fixes the course,
`?lowfx`, `?dpr=1`, `?backend=webgl`, `?nopost`.

## Run as yourself

The last card on the title screen ("YOU") turns one photo into a playable runner:

1. Pick a full-body photo.
2. Paste your own Viggle API key ([get one here](https://portal.viggle.ai/keys); new accounts start with 100 free credits).
3. Press CREATE. A few minutes later your character is on the platform.

One runner costs **30 credits ($0.30)**, charged to the account that owns the key. The finished character is stored in your
browser (IndexedDB), so you only pay once. If you already have a `.vsplat` exported from PINOC, the same panel loads it for free.

How it works (`src/pinoc.js`): `POST /v1/characters` with `type=vsplat` and `joint_set=full`, poll
`GET /v1/characters/{id}`, then `GET /v1/characters/{id}/export?download_type=vsplat`.
See the [Character 3D quickstart](https://docs.viggle.ai/v1/guides/quickstart-character-3d).

**There is no server and no shared key in this project.** The browser calls `apis.viggle.ai` directly with the player's key,
which is kept in `localStorage` on their device and sent nowhere else. If you fork this, keep it that way: never commit a key
and never ship one in the front end. `?mockapi` fakes the API so you can work on the panel without a key.

## License

Code: MIT ([LICENSE](LICENSE)). Characters, portraits and motion clips: see [ASSETS.md](ASSETS.md).

## 한글판 크레딧
원작: nanha0130/maple-run-fable (MIT). 캐릭터, 초상화, 모션 클립은 원작의 ASSETS.md 조건을 따르며 MIT가 아닙니다. 한글판은 번역을 위해 그대로 포함했을 뿐 이 프로젝트 밖에서 재사용하지 마세요.

</details>
