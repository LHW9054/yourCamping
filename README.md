<img src="docs/banner.png" width="100%" alt="BearCamping">

# BearCamping

<img src="https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Spring%20MVC-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring MVC"> <img src="https://img.shields.io/badge/MyBatis-B71C1C?style=flat-square" alt="MyBatis"> <img src="https://img.shields.io/badge/JSP%20%2F%20Servlet-3F6FB8?style=flat-square" alt="JSP / Servlet"> <img src="https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white" alt="jQuery"> <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap"> <img src="https://img.shields.io/badge/Oracle-C74634?style=flat-square" alt="Oracle">

[日本語](#日本語) | [한국어](#한국어)

## 日本語

全国のキャンプ場を検索し、天気の確認から予約・決済までできる Web サイトです。開発を学び始めた頃のチーム制作です。

| | |
|---|---|
| **練習した技術** | Spring MVC と MyBatis、会員認証、チーム開発 |
| **期間** | 2023.10 〜 2023.11（2か月） |
| **人数** | 5名 |
| **担当** | **会員機能** |
| **技術** | Java, Spring MVC, MyBatis, JSP, jQuery, Bootstrap, Oracle |

### 🙋 担当したこと

- **個人会員・事業者会員のログイン**（ID保存、ID/パスワード検索）
- **会員登録**（ID重複確認、メール認証、規約同意）
- **マイページ**（会員情報の確認・変更）
- キャンプ場一覧画面の実装に参加

### 💡 ポイント

- パスワードはソルト付きハッシュで保存します
- ID・パスワード・メール・規約のすべてを確認できたときだけ登録できます
- 他のメンバーの担当：DB設計、天気API、地図API、掲示板、予約・決済、管理者画面

### 🖼️ 画面

| メイン | キャンプ場の検索 |
|---|---|
| ![メイン](docs/main.png) | ![キャンプ場の検索](docs/list.png) |

| ログイン（担当） | 会員登録（担当） |
|---|---|
| ![ログイン（担当）](docs/login.png) | ![会員登録（担当）](docs/join.png) |

| ER図 |
|---|
| ![ER図](docs/erd.png) |


### 🚀 動かし方

Oracle と各 API のキー（天気、Kakao マップ、PortOne）が必要です。`secret.properties.example` を `secret.properties` にコピーして値を入れ、JSP 内の `YOUR_...` を自分のキーに置き換えてください。

---

## 한국어

전국 캠핑장을 검색하고 날씨 확인부터 예약·결제까지 할 수 있는 웹사이트입니다. 개발을 처음 배우던 시기에 만든 팀 프로젝트입니다.

| | |
|---|---|
| **연습한 기술** | Spring MVC와 MyBatis, 회원 인증, 팀 개발 |
| **기간** | 2023.10 ~ 2023.11 (2개월) |
| **인원** | 5명 |
| **담당** | **회원 기능** |
| **기술** | Java, Spring MVC, MyBatis, JSP, jQuery, Bootstrap, Oracle |

### 🙋 담당한 부분

- **개인·사업자 회원 로그인** (아이디 저장, ID/PW 찾기)
- **회원가입** (아이디 중복 확인, 이메일 인증, 약관 동의)
- **마이페이지** (회원 정보 확인·수정)
- 캠핑장 목록 화면 구현 참여

### 💡 포인트

- 비밀번호는 솔트를 붙인 해시로 저장합니다
- 아이디·비밀번호·이메일·약관이 모두 확인돼야 가입할 수 있습니다
- 다른 팀원 담당: DB 설계, 날씨 API, 지도 API, 게시판, 예약·결제, 관리자 페이지

### 🖼️ 화면

| 메인 | 캠핑장 검색 |
|---|---|
| ![메인](docs/main.png) | ![캠핑장 검색](docs/list.png) |

| 로그인 (담당) | 회원가입 (담당) |
|---|---|
| ![로그인 (담당)](docs/login.png) | ![회원가입 (담당)](docs/join.png) |

| ERD |
|---|
| ![ERD](docs/erd.png) |


### 🚀 실행 방법

Oracle과 API 키(날씨, 카카오맵, PortOne)가 필요합니다. `secret.properties.example`을 `secret.properties`로 복사해 값을 넣고, JSP의 `YOUR_...`를 본인 키로 바꾸세요.
