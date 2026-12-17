# 솔랭내기 점수판

롤 솔랭 내기용 팀 점수판이에요(참가자 2~20명). GitHub Pages에 올리면 주소만 알면 누구나 들어올 수 있고(계정 필요 없음), 기록은 Firebase에 저장돼서 모두에게 실시간으로 보여요.

파일 구성

- `index.html`: 사이트 본체예요.
- `firebase-config.js`: Firebase 설정값을 넣는 파일이에요. **직접 채워야 해요.**
- `firestore.rules`: Firebase 보안 규칙이에요. Firebase 콘솔에 붙여 넣는 용도이고, GitHub에는 안 올려도 돼요.

---

## 1단계: Firebase 준비 (약 10분, 무료)

1. https://console.firebase.google.com 에 구글 계정으로 들어가서 **프로젝트 추가**를 눌러요.
   - 이름은 아무거나 넣으면 돼요(예: `lolbet`).
   - Google 애널리틱스는 꺼도 돼요.
2. 왼쪽 메뉴에서 **빌드 → Firestore Database**로 가서 **데이터베이스 만들기**를 눌러요.
   - 위치는 `asia-northeast3 (서울)`로 골라요.
   - **프로덕션 모드**로 시작해요.
3. Firestore 화면의 **규칙** 탭을 열어요. 원래 있던 내용을 모두 지우고 `firestore.rules` 내용을 붙여 넣은 다음 **게시**를 눌러요.
4. 왼쪽 위 톱니바퀴를 눌러 **프로젝트 설정**으로 가요. **내 앱**에서 웹 아이콘 `</>`을 눌러 앱을 등록해요.
   - 앱 닉네임은 아무거나 넣으면 되고, Hosting 체크는 안 해도 돼요.
5. 화면에 나오는 `firebaseConfig = { ... }` 안의 값들을 `firebase-config.js`에 그대로 옮겨 적어요.

```js
export default {
  apiKey: "AIza...",
  authDomain: "lolbet-xxxx.firebaseapp.com",
  projectId: "lolbet-xxxx",
  storageBucket: "lolbet-xxxx.firebasestorage.app",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcd..."
};
```

> 이 값은 공개돼도 괜찮아요. 실제 보호는 3번에서 넣은 규칙이 담당해요.

## 2단계: GitHub Pages에 올리기 (약 5분)

1. https://github.com/new 에서 새 저장소를 만들어요.
   - 이름은 `lolbet` 같은 걸로 정해요.
   - **Public**으로 만들어요. 무료 계정은 Public 저장소에서만 Pages를 쓸 수 있어요.
2. 저장소 화면에서 **Add file → Upload files**를 눌러요. `index.html`과 설정값을 채운 `firebase-config.js`를 끌어다 놓고 **Commit changes**를 눌러요.
3. 저장소의 **Settings → Pages**로 가요.
   - Source는 **Deploy from a branch**를 골라요.
   - Branch는 `main`, 폴더는 `/ (root)`로 정하고 **Save**를 눌러요.
4. 1~2분 지나면 `https://내아이디.github.io/lolbet/` 주소로 접속돼요.

## 사용법

- **새로 만들기**에서는 내기 이름, 비밀번호, 마감일, 팀(2~4팀), 참가자 수(2~20명)와 각자의 이름·티어·팀을 정해요. 다 정하면 **참가 코드 6자리**가 나와요.
- **참가하기**에서는 참가 코드와 비밀번호를 넣고 들어가요. 한 번 들어가면 그 기기에서는 다음부터 바로 열려요.
- 상단의 **초대 링크 복사**를 누르면 코드가 미리 채워진 링크가 복사돼요. 비밀번호는 링크에 들어가지 않으니 따로 알려 줘야 해요.
- **설정**에서 참가자 수, 이름, 티어, 팀, 마감일, 비밀번호를 바꿀 수 있어요. 비밀번호를 바꾸면 다른 사람들은 새 비밀번호로 다시 참가해야 해요.

## 보안 참고

- 내기 데이터는 `참가 코드 + 비밀번호`로 만든 해시 주소에 저장돼요. 그래서 둘 다 알아야 내기를 찾을 수 있고, 전체 내기 목록은 아무도 볼 수 없어요.
- 친구끼리 쓰는 용도로는 충분하지만, 은행 수준의 보안은 아니에요. 비밀번호는 다른 곳에서 쓰지 않는 걸로 정해 주세요.
- Firebase 무료 요금제(Spark)는 하루 읽기 5만 회까지예요. 10명이 쓰기에는 넉넉해요.
