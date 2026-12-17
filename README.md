# Camera Angle Tool 카메라 앵글 도구

[한국어](#한국어) · [English](#english)

브라우저에서 3D로 카메라 앵글과 움직임을 잡고, 영상·이미지 AI 프롬프트로 옮기는 도구입니다.
A browser-based 3D tool for planning camera angles and moves, then turning them into prompts for AI image/video tools.

![Camera tool → AI image: the angle you set is the angle you get](assets/hero.webp)

**Demo**: https://komodo-vulture.github.io/camera-angle-tool

## 도구에서 잡은 앵글 → AI 이미지 · Angle in the tool → AI image

도구에서 앵글과 구도를 잡고 화면을 저장한 뒤, 마네킹을 참고 이미지로 AI 이미지 도구에 넣어 같은 구도로 만든 결과입니다. 같은 구도에서 컨셉만 바꿨습니다. 구도 때문에 여러 번 고칠 필요 없이, 원하는 구도를 잡아서 첨부하면 끝입니다.
I set the angle and framing in the tool, saved the frame, and used it as the reference for an AI image tool, keeping the framing and changing only the concept. No more re-rolling for composition: frame it once, attach it, done.

| | 컨셉 1 · Concept 1 | 컨셉 2 · Concept 2 | 컨셉 3 · Concept 3 |
|---|---|---|---|
| **SHOT 1**<br>하이앵글 · 원형 어안 · High angle, circular fisheye | <img src="assets/ai_s1_c1.jpg" width="220"> | <img src="assets/ai_s1_c2.jpg" width="220"> | <img src="assets/ai_s1_c3.jpg" width="220"> |
| **SHOT 2**<br>눈높이 · 측면 · Eye level, side profile | <img src="assets/ai_s2_c1.jpg" width="220"> | <img src="assets/ai_s2_c2.jpg" width="220"> | <img src="assets/ai_s2_c3.jpg" width="220"> |

<p>
  <img src="assets/tool_s1.jpg" width="300" alt="SHOT 1 in the tool">
  <img src="assets/tool_s2.jpg" width="300" alt="SHOT 2 in the tool">
</p>

## 데모 · Demo clips

| | |
|---|---|
| <img src="assets/orbit.gif" width="320"><br>**드론 오빗 · Drone orbit** | <img src="assets/vertigo.gif" width="320"><br>**달리줌 · Dolly zoom** |
| <img src="assets/whip.gif" width="320"><br>**휩팬 + 속도 곡선 · Whip pan with a speed curve** | <img src="assets/rack.gif" width="320"><br>**랙포커스 · Rack focus** |
| <img src="assets/pushfish.gif" width="320"><br>**푸시인 + 어안 · Push-in with fisheye** | <img src="assets/light.gif" width="320"><br>**조명 프리셋 · Lighting presets** |

<p>
  <img src="assets/desktop.png" width="520" alt="Desktop">
  <img src="assets/mobile.png" width="200" alt="Mobile">
</p>
<p>
  <img src="assets/fisheye.png" width="360" alt="Fisheye">
  <img src="assets/dof.png" width="360" alt="Depth of field">
</p>

---

## 한국어

AI 영상·이미지를 만들 때마다 카메라 앵글을 말로 설명하기 어려워서 직접 만든 도구입니다. 설치 없이 브라우저에서 바로 열립니다. 폰과 컴퓨터 모두에서 쓸 수 있어요.

### 기능
- **앵글**: 3D 화면에서 카메라 위치·각도를 잡고, 위에서 내려다보는 배치도에서 카메라·피사체·조명을 드래그
- **렌즈**: 14–200mm 렌즈, 센서 크기, 어안(꽉 찬 / 원형), 아나모픽 2×·1.33×, 피사계 심도
- **카메라 무브**: 팬, 틸트, 달리, 트럭, 붐, 페데스탈, 줌, 오빗, 지미집, 달리줌, 랙포커스, 롤, 핸드헬드. 추천 세트, 키프레임, 직접 녹화, 속도 곡선 편집
- **조명·피사체**: 방향·높이·세기·색온도와 조명 프리셋, 여러 피사체, glb/obj 불러오기
- **저장·내보내기**: 앵글과 무브 저장, 샷 리스트/스토리보드 PNG, 시작·끝 프레임 PNG, 영상(WebM), 프롬프트 문장(한/영)
- 장면 공유 코드, 한국어/영어 화면 전환

### 사용법
1. 위 Demo 링크를 엽니다.
2. 피사체를 놓고 카메라 앵글을 잡습니다.
3. 필요하면 Moves 탭에서 카메라 무브를 고릅니다. 무브는 지금 카메라 위치에서 시작합니다.
4. 프롬프트 문장이나 시작·끝 프레임을 내보내 Higgsfield, Kling 등에 씁니다. 툴마다 받는 입력이 다르니 각 툴에서 확인해 주세요.

### 내 컴퓨터에서 실행
`index.html`을 브라우저로 열면 됩니다. 로컬 서버로 열려면 `python3 -m http.server 8000` 후 http://localhost:8000 을 엽니다. three.js를 CDN에서 불러오므로 처음에는 인터넷이 필요합니다.

### 참고
- 저장한 앵글·무브·샷·언어 설정은 그 기기 브라우저에 저장됩니다. 다른 기기로 옮길 때는 장면 공유 코드를 쓰세요.
- 무브 녹화(WebM)는 WebM을 지원하는 브라우저가 필요합니다. 최신 Chrome, Edge는 되고 Safari는 안 될 수 있습니다.
- 마네킹은 단순한 도형입니다. 외모가 아니라 구도를 보려고 대신 세워 두는 용도입니다.

### 라이선스
[PolyForm Noncommercial 1.0.0](LICENSE) + 추가 허용.
- 이 도구로 만든 결과물(이미지, 영상, 프롬프트)은 **상업적으로 써도 됩니다.**
- 도구 자체나 수정본을 **판매하거나 유료 서비스로 제공하는 것은 안 됩니다.**

### 만든 사람
Hyunji Shin (신현지) · https://github.com/komodo-vulture

### 크레딧
[three.js](https://threejs.org) (MIT)

---

## English

I built this because describing camera angles in words every time I make AI video was a pain. It runs in the browser with nothing to install, on a phone or a computer.

### Features
- **Angles**: set camera position and angle in 3D; drag camera, subjects and lights on a top-down layout map
- **Lenses**: 14–200mm lenses, sensor sizes, fisheye (full / circular), anamorphic 2× and 1.33×, depth of field
- **Camera moves**: pan, tilt, dolly, truck, boom, pedestal, zoom, orbit, jib, dolly zoom, rack focus, roll, handheld, with presets, keyframes, live-take recording and an editable speed curve
- **Lights and subjects**: direction, height, intensity, colour temperature and lighting presets, multiple subjects, glb/obj import
- **Save and export**: saved angles and moves, shot list / storyboard PNG, start and end frame PNGs, video (WebM), prompt text (EN/KO)
- Scene share codes, Korean/English UI toggle

### How to use
1. Open the demo link above.
2. Place a subject and set up the camera angle.
3. Pick a camera move in the Moves tab if you need one. A move starts from the current camera position.
4. Export the prompt text or start/end frames and use them in Higgsfield, Kling, etc. Each tool accepts different inputs, so check what yours takes.

### Run it locally
Open `index.html` in a browser. To serve it, run `python3 -m http.server 8000` and open http://localhost:8000. three.js loads from a CDN, so you need an internet connection the first time.

### Notes
- Saved angles, moves, shots and the language setting live in that device's browser. Use a scene share code to move them to another device.
- Recording a move (WebM) needs a browser with WebM support. Recent Chrome and Edge work; Safari may not.
- The mannequins are simple shapes that stand in for people so you can judge framing, not appearance.

### License
[PolyForm Noncommercial 1.0.0](LICENSE) plus an additional grant.
- Outputs made with the tool (images, videos, prompts) **may be used commercially.**
- **Selling the tool or modified versions, or offering it as a paid service, is not allowed.**

### Author
Hyunji Shin · https://github.com/komodo-vulture

### Credits
[three.js](https://threejs.org) (MIT)

> v0.1 beta. Feedback and bug reports are welcome via Issues.
