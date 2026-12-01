# 단소로 연주해요 (초등 5학년 음악 74~75쪽) — GitHub Pages 배포 패키지

지학사 초등 5학년 음악 교과서 **74~75쪽 ‘단소로 연주해요’** (및 83쪽 연계곡 ‘아리랑’) 학습 웹앱의 **GitHub Pages 즉시 배포용 정적 빌드 폴더**입니다.

- 별도의 Node.js 설치나 빌드 과정 없이 **그대로 GitHub 저장소에 올리면 바로 배포**됩니다.
- 모든 내부 자산 경로(`./assets/...`, `./images/...`)가 상대 경로로 구성되어 저장소 하위 주소(`https://<아이디>.github.io/<저장소명>/`)에서도 정상 작동합니다.
- HTTPS 환경(GitHub Pages)에서 배포되므로 **아이패드 마이크 입김 감지 기능**도 정상 활성화됩니다.

---

## 배포 방법 1: 웹 브라우저에서 바로 올리기 (Git / Node 설치 불필요, 추천)

1. [GitHub](https://github.com)에 로그인하고 우측 상단 **`+` → `New repository`** 를 클릭합니다.
2. 저장소 이름(예: `danso`)을 입력하고 **Public**을 선택한 뒤 **`Create repository`** 를 누릅니다.
3. 생성된 저장소 안내 화면에서 **`uploading an existing file`** 링크를 클릭합니다.
4. 이 폴더(`danso-github-pages`) 안의 **모든 파일과 폴더**(`index.html`, `404.html`, `favicon.svg`, `README.md`, `.nojekyll`, `assets`, `images`)를 선택해 업로드 영역에 드래그 앤 드롭합니다.
   - *참고*: `.nojekyll`이 숨김 파일로 보이지 않아 빠지더라도 웹앱은 정상 작동합니다.
5. 아래 **`Commit changes`** 버튼을 클릭합니다.
6. 저장소 상단 **`Settings` → 왼쪽 메뉴 `Pages`** 로 이동합니다.
7. **Build and deployment → Source**를 **`Deploy from a branch`** 로 두고, Branch를 **`main` / `/ (root)`** 로 선택한 뒤 **`Save`** 를 누릅니다.
8. 약 1~2분 후 페이지 상단에 표시되는 주소(`https://<아이디>.github.io/<저장소명>/`)로 접속합니다.

---

## 배포 방법 2: Git 명령어로 푸시하기 (Git 설치된 PC)

```bash
cd danso-github-pages
git init
git add .
git commit -m "Deploy: 단소로 연주해요 웹앱"
git branch -M main
git remote add origin https://github.com/<아이디>/<저장소명>.git
git push -u origin main
```

푸시 후 저장소 **Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)` → Save** 를 설정하면 완료됩니다.

---

## 포함된 기능
- **단소 운지 익히기**: 아이패드 멀티터치 / 탭 토글, 실제 방향 ↔ 운지표 방향 전환, 보통/세게 불기(청중 𣲀·청임 淋), 마이크 입김 감지, 율명 퀴즈 및 74쪽 활동 2
- **박자 리듬 게임**: 개구리 소리(굿거리), 약하게 세게(자진모리), 아리랑(세마치) — 공식 음원 60fps 싱크, 배속 조절, 실시간 정간보·미니 단소 연동
- **참고 자료 · 기록**: 교과서 QR 공식 영상·단소 운지표, 수록곡 음원 주크박스, 75쪽 활동 4 연습 기록지(`localStorage` 자동 저장)
