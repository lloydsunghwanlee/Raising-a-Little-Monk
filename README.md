# 동자스님 키우기 · Raising a Little Monk

엄마를 기다리며 산사에서 자라는 동자승의 7년을 함께하는 힐링 육성 웹 게임입니다. 브라우저에서 `index.html` 을 열거나 GitHub Pages 주소로 접속해 플레이하세요.

A cozy raising game about a little monk who grows up at a mountain temple for seven years, waiting for Mom. Open `index.html` in a browser or play on GitHub Pages.

## 언어 / Language

- 한국어: https://lloydsunghwanlee.github.io/raising-a-little-monk/?lang=ko
- English: https://lloydsunghwanlee.github.io/raising-a-little-monk/?lang=en

주소에 `?lang=` 이 없으면 기기 언어를 보고 정해요. 첫 화면과 설정(⚙)의 「한국어 / English」 단추로 언제든 바꿀 수 있고, 키우던 기록은 그대로 이어져요. 산사 마당(멀티플레이)에서는 한국어·영어 사용자가 같은 마당에서 만나요.

번역 고치기: 게임 글자는 코드에서 `L("한국어 원문")` 으로 감싸 두었고, 영어는 `index.html` 안의 `EN` 사전에 같은 원문을 키로 들어 있어요. 문장을 새로 넣거나 고칠 때는 두 곳을 함께 고쳐 주세요.

## 회원가입 · 로그인 · 서버 (Firebase)

- **회원가입/로그인**: 이메일 + 비밀번호 (Firebase 인증). 첫 화면·설정(⚙)의 「👤 로그인 / 회원가입」. 비밀번호 재설정 메일 지원.
- **산사 마당(멀티플레이)**: 로그인한 동자승끼리 Firebase 실시간 데이터베이스 서버를 거쳐 한 마당에 모여요. 한 마당 최대 100명(`SRV_MAX`). 위치·인사말 번호·합장·선물·범종만 오가고 자유 채팅은 없어요.
- **기록 저장**: 로그인하면 키우던 기록이 계정에도 저장돼서(1분에 한 번, 창을 닫을 때) 다른 기기에서 이어 할 수 있어요.
- 서버 설정이 없으면(예: Firebase 설정 전) 산사 마당은 예전처럼 서버 없는 연결(Trystero)로 열려요.

설정 파일: `firebase.json`(호스팅 + 데이터베이스 규칙), `database.rules.json`(보안 규칙). 웹 설정값은 `index.html` 의 `FB_CFG`, 비어 있으면 Firebase Hosting 의 `/__/firebase/init.json` 에서 읽어요.

규칙·호스팅 배포: `firebase deploy --only database,hosting --project littemonk-5e91e`

로컬 시험: `firebase emulators:start --only auth,database --project demo-dongja` 후 `index.html?fbemu=127.0.0.1` 로 열기.

Firebase 무료(Spark) 요금제는 실시간 데이터베이스 동시 접속이 100개까지예요. 게임은 산사 마당에 있거나 기록을 저장하는 순간에만 서버에 연결해요. 더 많이 받으려면 종량제(Blaze)로 바꾸면 돼요.
