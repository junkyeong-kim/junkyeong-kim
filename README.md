**한국어** | [English](README.en.md)

# 안녕하세요, 김준경입니다 👋

팀 프로젝트로 서비스 만드는 과정을 배우고 있는 대학생입니다.
2026년 2학기에는 팀 프로젝트 두 개에서 백엔드를 맡았습니다.

## 관심 분야: AI를 활용한 서비스 개발

세부 직무는 아직 찾아가는 중이지만, AI로 사람들의 불편을 줄이는 서비스를 만드는 일에 관심이 있습니다.

| 경험 | 관심 분야와의 연결 |
|---|---|
| 책다듬이 | 실제로 동작하는 서비스에서 서버의 보상 파트를 만들고 팀과 협업한 경험 |
| 웹 이용 AI 도우미 | 사용자의 불편을 찾아 AI 서비스로 기획하고 설계한 경험 |
| Pocket Arcade | 게임 하나와 점수·랭킹 백엔드를 만든 경험 |
| 기계학습 수업 | 데이터로 모델을 학습하고 평가하는 과정을 배움 |

## 프로젝트

### 📚 [책다듬이](https://github.com/soo123123/chaekdami)

연속 달성과 보상으로 꾸준한 독서를 돕는 모바일 앱 · 캡스톤디자인 팀 프로젝트 · 2026.09 ~ 2026.12

**맡은 일: 백엔드 — 보상, 상점, 퀘스트, D-day, 주간 랭킹 (API 10개)**

| 문제 | 해결 |
|---|---|
| 요청이 겹치거나 다시 오면 보상이 두 번 지급될 수 있음 | 보상 계정 잠금, 지급 이력 확인, DB UNIQUE 제약으로 한 번만 지급 |
| 앱이 보상 요청에 실패하면 읽은 기록의 보상을 못 받음 | 다음에 보상이나 D-day를 조회할 때 서버가 대신 정산 |
| 사진 인증 조회가 실패하면 기본 보상까지 취소됨 | 사진 인증 조회를 트랜잭션 밖으로 분리 |

`Java 21` `Spring Boot` `Spring Data JPA` `PostgreSQL` `JUnit`

[보상 코드](https://github.com/soo123123/chaekdami/tree/main/backend/src/main/java/com/chaekdami/reward) · [D-day 코드](https://github.com/soo123123/chaekdami/tree/main/backend/src/main/java/com/chaekdami/dday) · [내 커밋](https://github.com/soo123123/chaekdami/commits/main?author=junkyeong-kim)

### 🧭 어린이·어르신을 위한 웹 이용 AI 도우미

어려운 용어와 복잡한 화면 때문에 웹 이용이 힘든 사람을 돕는 브라우저 확장 프로그램 · 취업과 진로 개인 과제 · **기획·설계 단계**

**맡은 일: 기획과 설계 전체 (개인 과제)**

- 주요 기능: 어려운 용어를 쉬운 말로 바꾸기, 다음에 누를 버튼 안내, 음성 안내, 위험한 화면 경고
- 개인정보 보호: 비밀번호는 수집하거나 대신 입력하지 않고, 이용 기록은 저장하지 않도록 설계
- 작성한 문서: 요구사항, 유스케이스, 아키텍처, 화면 흐름, 명명규칙

### 🎮 Pocket Arcade

미니게임 4종을 담은 모바일 앱 · 모바일프로그래밍 팀 프로젝트 · 2026.11 ~ 2026.12 · 비공개 저장소

**맡은 일: 세로 슈팅 게임, Firebase 백엔드**

- 슈팅 게임: 이동과 자동 발사, 시간이 지날수록 강해지는 적, 아이템·폭탄·보호막
- 백엔드: Firebase로 게임 점수 저장과 랭킹

`Unity` `C#` `Flutter` `Firebase`

## AI와 함께 개발하는 방법

코드 작성에는 Claude Code를 적극적으로 활용합니다. 대신 무엇을 만들지 정하고 결과를 확인하는 일은 제가 맡습니다.

1. **먼저 정하기:** 기능의 규칙과 예외 상황을 문서로 정리합니다.
2. **AI로 구현하기:** 정한 내용을 바탕으로 코드와 테스트를 만듭니다.
3. **읽고 확인하기:** 코드를 읽으며 흐름을 이해하고, 이상한 부분은 다시 묻고 고칩니다.
4. **팀과 맞추기:** Pull Request로 공유하고 문서를 코드에 맞게 고칩니다.

책다듬이의 [작업 계획서](https://github.com/soo123123/chaekdami/tree/main/docs/specs)와 [AI 작업 규칙](https://github.com/soo123123/chaekdami/blob/main/AGENTS.md)에서 팀이 일한 방식을 볼 수 있습니다.

## 사용해 본 기술

| 분야 | 기술 |
|---|---|
| 서버 | Java, Spring Boot, Spring Data JPA |
| 데이터 | PostgreSQL, Cloud Firestore |
| 앱·게임 | Flutter, Unity (C#) |
| 협업 | Git, GitHub Pull Request, Notion |
| AI 도구 | Claude Code |
