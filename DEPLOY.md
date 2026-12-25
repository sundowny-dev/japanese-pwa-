# 📱 배포 안내 — GitHub Pages에 올리고 안드로이드 홈 화면에 추가하기

이 폴더(`japanese-pwa`)는 서버 없이 동작하는 외국어 학습 앱이에요. 일본어·중국어(하루 5문장, 7일)와 한중일 한자 비교(간체·번체·한국·일본) 탭이 들어 있어요.
아래 **5단계**만 따라 하면 무료로 주소를 만들고, 안드로이드 크롬에서 홈 화면 아이콘으로 쓸 수 있어요.
(컴퓨터 크롬/엣지에서 하는 걸 추천해요. 폰에서도 같은 메뉴로 할 수 있어요.)

준비물: 구글 계정(로그인용) 하나.

---

## 1단계. GitHub에 로그인하기

- 주소창에 **github.com** 입력 → **Sign in**(로그인).
- 계정이 없으면 **Sign up**으로 새로 가입해요.

## 2단계. 새 저장소(Repository) 만들기

- 오른쪽 위 **+** 버튼 → **New repository** 클릭.
- **Repository name**에 `japanese-pwa` 입력.
- **Public** 선택 (무료 GitHub Pages는 공개 저장소여야 해요).
- 나머지는 그대로 두고 맨 아래 **Create repository** 클릭.

## 3단계. 앱 파일 올리기

- 저장소 화면 가운데의 **uploading an existing file** 링크를 클릭해요.
  (안 보이면 **Add file → Upload files**.)
- 파일 탐색기에서 `japanese-pwa` 폴더를 열고, **안에 있는 것들을 전부** 끌어다 놓아요:
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - `data` 폴더 (안에 `ja.json`, `zh.json`, `hanja.json`)
  - `icons` 폴더 (안에 `icon-192.png`, `icon-512.png`)
- `data`·`icons` 폴더를 통째로 끌어다 놓아야 폴더 구조가 그대로 유지돼요.
- 아래 초록색 **Commit changes** 버튼 클릭. (이미 `japanese-pwa.zip`을 받았다면 압축을 풀어서 그 안의 파일을 올려요.)

## 4단계. GitHub Pages 켜기

- 저장소 위쪽 **Settings** → 왼쪽 메뉴 **Pages**.
- **Build and deployment**에서:
  - **Source**: `Deploy from a branch`
  - **Branch**: `main` → 폴더 `/(root)` 선택 → **Save**.
- 1~2분 기다린 뒤 새로고침하면 Pages 화면 위쪽에 주소가 떠요:
  `https://<내 깃허브 아이디>.github.io/japanese-pwa/`

## 5단계. 안드로이드 크롬에서 홈 화면에 추가하기

- 폰의 **Chrome**에서 위 주소를 엽니다. (꼭 `https://`로 시작하는 주소!)
- 오른쪽 위 **⋮** 메뉴 → **홈 화면에 추가** 클릭.
- **설치**(또는 **추가**) → 홈 화면에 **일본어5** 아이콘이 생겨요.
- 아이콘을 누르면 주소창 없는 앱처럼 열리고, 한 번 연 뒤에는 인터넷이 없어도 열려요.

> iPhone을 쓴다면: Safari에서 같은 주소를 열고 → 공유 버튼 → **홈 화면에 추가**.

---

## ✅ 잘 됐는지 확인하기

- 주소가 `https://...github.io/japanese-pwa/`로 열리고 제목이 **일본어 매일 5문장**으로 보이면 성공이에요.
- 처음 한 번은 인터넷으로 열어야 35문장과 앱 파일이 폰에 저장돼요. 그 뒤에는 오프라인에서도 열려요.
- 앱 안에서 Day 1~7, 4지선다·빈칸·카드·콤보·오답 복습을 눌러 보며 확인해요.
- 발음 듣기 버튼(🔊)을 눌렀을 때 소리가 안 나면 폰 설정에서 일본어 음성을 확인해요:
  - **Android**: 설정 → 언어·입력 → 텍스트 음성 변환(또는 TTS) → Google 음성 엔진 → 일본어 음성 데이터 다운로드
  - **iPhone**: 설정 → 손쉬운 사용 → 말하기 콘텐츠 → 음성 → 일본어 추가

---

## 🔧 나중에 문장을 바꾸거나 앱을 고칠 때

1. GitHub 저장소에서 바꿀 파일을 열고 연필(Edit) 아이콘 → 수정 → **Commit changes**.
   (새 파일로 덮어쓰려면 **Add file → Upload files**로 다시 올려요.)
2. `index.html`·`manifest.json`·`data/*.json`을 고쳤다면 `sw.js` 맨 위의
   `const CACHE = 'ja-pwa-v2';`을 **`ja-pwa-v3`** 처럼 버전을 하나 올려 주세요.
   (폰에 남아 있는 예전 파일 대신 새 파일이 받아져요.)
3. 폰에서 앱을 완전히 닫았다가 다시 열거나, Chrome에서 페이지를 두 번 새로고침해요.
4. `data/ja.json`·`data/zh.json`의 문장을 추가할 때는 각 문장에 `id`, `day`, `sentence`, `reading`, `meaning`, `tip`을 모두 넣고,
   `day`는 1~7 중 하나로 맞춰요. (앱이 같은 날 문장에서 퀴즈 보기를 자동으로 만들어요.)
   - 중국어(`zh.json`)는 `sentence`에 간체, `traditional`에 번체, `reading`에 병음을 넣어요. 빈칸 위치를 직접 정하려면 `blank: { "head": …, "answer": … }`를 넣으면 돼요.
   - 한자(`hanja.json`)는 `characters` 배열에 `ko`(훈·음), `hun`, `eum`, `koWords`, `simp`, `trad`, `pinyin`, `jp`, `jpOn`, `jpKun`, `zhWord…`, `jpWord…`, `note`를 넣어요.
   - 진행 기록은 탭마다 따로 저장돼요(`ja_progress_v1`, `zh_progress_v1`, `hanja_progress_v1`, 마지막으로 본 탭은 `lang_tab_v1`).

---

## 🗂 파일 설명

| 파일 | 하는 일 |
|---|---|
| `index.html` | 앱 화면과 게임 로직 전체 (일본어·중국어 4종 게임, 한자 비교 카드·퀴즈, 오답 복습, 연속 학습일, 발음 듣기) |
| `data/ja.json` | 일본어 7일치 35문장 데이터 (하루 5문장) |
| `data/zh.json` | 중국어 7일치 35문장 데이터 (간체·번체·병음·뜻·팁) |
| `data/hanja.json` | 한중일 한자 비교 7일치 35자 (간체·번체·한국 훈·음·일본 신자체·읽기·단어) |
| `manifest.json` | 앱 이름·아이콘·홈 화면 설치 설정 |
| `sw.js` | 오프라인 캐시 (`CACHE = 'ja-pwa-v2'`) |
| `icons/icon-192.png`, `icons/icon-512.png` | 홈 화면 아이콘 |
| `DEPLOY.md` | 이 안내 파일 |

---

## 🆘 안 될 때

| 증상 | 해결 |
|---|---|
| 주소를 열면 **404** | 4단계를 다시 확인해요. Branch가 `main`, 폴더가 `/(root)`인지, 저장소 안에 `index.html`이 바로 보이는지 확인. Pages 저장 후 1~2분 더 기다려요. |
| **홈 화면에 추가** 메뉴가 없어요 | Chrome 메뉴(⋮)를 아래로 스크롤해 찾아보고, 주소가 `https://`가 맞는지 확인해요. 삼성 인터넷이면 다른 브라우저 대신 Chrome에서 열어요. |
| 문장을 불러오지 못했어요 | 인터넷 연결을 확인하고 새로고침해요. `data` 폴더 안에 `ja.json`·`zh.json`·`hanja.json`이 모두 있는지 확인해요. |
| 고친 내용이 안 보여요 | `sw.js`의 CACHE 버전을 올렸는지 확인하고, 앱을 완전히 닫았다가 다시 열어요. |
| 소리가 안 나요 | 위의 TTS 설정을 확인해요. 기기에 일본어 음성이 없으면 브라우저가 영어식으로 읽을 수 있어요. |
