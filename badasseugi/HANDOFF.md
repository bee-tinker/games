# 곰돌이 받아쓰기 인수인계 (2026-11-29, 앱 버전 1.0.0 기준)

폰 Claude(클라우드 세션)에서 이 문서만 읽고 바로 이어서 작업할 수 있게 정리한 내용이다.
짐코치(`pt/HANDOFF.md`)와 같은 방식으로 운영한다.

## 1. 무엇을 만들고 있나

- **곰돌이 받아쓰기**: 6~8세 아이와 부모가 쓰는 **무료 받아쓰기 웹앱(PWA)**. 로그인 없음, 서버 없음.
- 흐름: 문제 넣기(급수표 사진 글자 인식 또는 직접 입력) → 폰이 문장을 읽어 줌 → 아이는 종이에 씀 → O/X 채점 → 틀린 것만 다시 → 다 맞히면 칭찬 화면.
- 설정과 넣은 문제는 브라우저 저장소(localStorage, 키 `gomdori-badasseugi-v1`)에만 저장한다.
- 사진은 기기 안에서만 처리한다(PaddleOCR ONNX → 실패하면 Tesseract). 사진을 서버로 보내는 코드를 넣지 말 것.

## 2. 주소

| 무엇 | 주소 |
|---|---|
| 폰 앱(배포) | https://bee-tinker.github.io/games/badasseugi/app/ |
| 앱 코드 | `badasseugi/app/` (`index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`) |
| 블로그 속 앱 | https://gomdori-badasseugi.blogspot.com/p/blog-page.html (블로거 페이지 iframe `srcdoc`에 들어 있는 같은 앱) |
| 블로그 | https://gomdori-badasseugi.blogspot.com/ (애드센스 신청 준비 중, 12/9 이후 신청 예정) |
| 블로그 글 원고 백업 | 비공개 저장소 `bee-tinker/badasseugi` (`글초안/`) — 앱 코드의 기준은 이제 이 폴더(`games/badasseugi/app`) |
| 저장소 | `bee-tinker/games` (**공개**), GitHub Pages는 `main` 브랜치 루트에서 배포 |

## 3. 고치고 배포하는 방법

1. `badasseugi/app/index.html`을 고친다.
2. **버전 올리기:** `badasseugi/app/sw.js`의 `var CACHE='badasseugi-v1.0.0';` 숫자를 올린다(예: v1.0.1).
3. 작업 브랜치에 커밋·푸시 → `main`으로 PR을 만들고, **사용자에게 무엇이 바뀌는지 알리고 확인받은 뒤** 합친다(공개 저장소).
4. Pages가 약 1분 뒤 배포한다. `curl -s https://bee-tinker.github.io/games/badasseugi/app/sw.js | grep badasseugi-v`로 새 버전을 확인한다.
5. 화면(HTML)은 인터넷 우선이라 폰에서 앱을 다시 열면 새 버전이 바로 보인다.

### 블로거 속 앱도 맞추기 (중요)

- 블로그 페이지의 앱은 **따로 들어 있는 복사본**이다. 앱을 고치면 블로거 페이지도 같은 내용으로 바꿔야 한다.
- 블로거 페이지에는 `badasseugi/app/index.html`에서 **PWA 전용 줄을 뺀 것**을 넣는다:
  - `<head>`의 `theme-color` ~ `apple-touch-icon` 8줄
  - `</body>` 바로 앞 서비스 워커 등록 `<script>` 블록
  - viewport의 `, viewport-fit=cover`
- 블로거 편집은 구글 로그인이 필요해서 클라우드 세션에서는 할 수 없다. **PC의 Claude(데스크톱 앱)에서 하거나, 사용자에게 "블로거 반영은 PC에서 해야 한다"고 알린다.**

## 4. 테스트하는 방법

- 로컬: `cd badasseugi/app && python3 -m http.server 8765` 후 Playwright로 390×780(폰 크기, `devices['iPhone SE']` 등)에서 눌러 본다.
- 매번 확인: 스크립트 오류 없음, 화면마다 스크롤 없이 한 화면에 들어오는지.
- 글자 인식(OCR)은 jsdelivr·huggingface에서 도구를 내려받는다. 클라우드 환경에서 이 주소가 막혀 있으면 OCR은 테스트할 수 없으니, 그렇다고 보고한다(직접 입력 흐름은 테스트 가능).
- 음성(TTS)은 테스트 브라우저에서 소리 확인이 안 된다. 실제 폰 확인은 사용자에게 부탁한다.

## 5. `index.html` 구조 (한 파일, 약 90KB)

| 부분 | 내용 |
|---|---|
| 설정 기본값 `DEF` | 속도 5(1~9단계), 읽는 횟수 3(1~5번), 쓰는 시간 8초(5·8·10·15·20), 문장 부호 읽기 끔, 띄어쓰기 채점 켬 |
| 화면 `SCREENS` | home, source, srcphoto, edit, same, speed, rep, gap, pun, sp, ready, play, grade, result |
| 캐릭터 `BEAR` | 첫 화면 캐릭터 그림(webp를 base64로 넣음). 앱 아이콘도 이 그림으로 만들었다 |
| 문제 넣기 | 사진(카메라/사진첩) → 네 귀퉁이 맞추기·핀치 확대 → 인식(최대 10줄, 번호 자동) → 고치기. 직접 입력은 줄 수 제한 없음 |
| 읽어 주기 | Web Speech API, 띄어쓰기마다 잠깐 쉼, 안드로이드 앱 안에서는 `ttsCap` 사용 |
| 채점·결과 | 번호 눌러 O/X, 틀린 것만 다시, 다 맞히면 칭찬 화면 |

## 6. 사용자가 정한 것 (바꾸지 말 것)

- 답변은 한국어 합니다체, 단계별·표 형식.
- 아이용이라 화면 글씨는 쉬운 말, 큰 버튼. 무료·로그인 없음·사진은 기기 안에서만.
- **앱 화면 안에는 광고를 넣지 않는다**(아이 실수 클릭 방지). 애드센스 광고는 블로그 페이지 바깥쪽에만.
- 공개 저장소이므로 실명·이메일·전화번호·API 키를 넣지 않는다.
- 블로그 글 원고는 이 공개 저장소에 올리지 않는다(비공개 `bee-tinker/badasseugi`에만).

## 7. 다음 할 일

- [ ] 사용자가 폰에 설치해서 써 보며 모은 불편한 점 반영
- [ ] 실제 폰에서 사진 인식 정확도·소리 확인 (아직 검증 안 됨)
- [ ] 글자 인식 개선은 애드센스 승인 뒤로 미룸
