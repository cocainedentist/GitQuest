# GitQuest
 
할 일을 퀘스트처럼 관리하는 게임형 투두 앱입니다.
퀘스트를 끝내면 경험치가 쌓여 레벨이 오르고, 완료 기록은 GitHub 잔디처럼 표시됩니다.
 
<img width="1728" height="962" alt="image" src="https://github.com/user-attachments/assets/7d6934cf-c860-4c53-99cc-678defd89c89" />

 
## 기능
 
### 퀘스트
- 퀘스트 추가, 완료, 삭제
- 난이도별 경험치: Easy 20 / Normal 35 / Hard 50
- 카테고리(태스크, 버그픽스, 사이드, 공부, 기타)와 진행 중 / 완료 상태로 필터링
 
### 레벨과 칭호
- 300 XP마다 레벨 업
- 레벨에 따라 칭호가 바뀜 (예: Lv.1 "새로운 시작을 하는", Lv.8 "모두가 인정하는")
- 완료를 취소하면 받은 경험치도 다시 빠짐
 
### 기록
- **잔디**: 최근 4주 동안 날짜별로 완료한 퀘스트 수를 색으로 표시
- **스트릭**: 하루도 빠짐없이 퀘스트를 완료한 연속 일수. 오늘 아직 완료한 게 없으면 어제까지 기준으로 계산
- **활동 로그**: 퀘스트 등록, 완료, 레벨 업, 타이머 종료를 최근 50개까지 기록
 
### 집중 타이머
- 45분 / 25분 / 10분 프리셋
- 시작, 일시정지, 초기화
- 끝나면 활동 로그에 기록
 
### 프로필
- 이름, 직함(기본값 "학생"), 텍스트 얼굴(`:-)` 같은 이모티콘) 변경
 
## 기술 스택
 
| 구분 | 사용 |
| --- | --- |
| 프레임워크 | React 19, TypeScript |
| 빌드 | Vite |
| 상태 관리 | Zustand (`persist`로 localStorage에 저장) |
| 라우팅 | React Router |
| 스타일 | Tailwind CSS |
| 아이콘 | lucide-react |
 
## 구조
 
```
src
├── components        # 퀘스트 보드, 잔디, 타이머, 활동 로그 등
│   └── ui            # Button, Card, Badge, XpBar 같은 공용 컴포넌트
├── pages             # Home, ProfileSettings
├── store             # useQuestStore (전체 상태와 로직)
├── types             # Quest, User, ActivityLog 등 타입 정의
└── styles
```
 
상태와 계산 로직(레벨, 스트릭, 잔디 데이터)은 `useQuestStore` 하나에 모아 두고, 컴포넌트는 화면 표시만 맡도록 나눴습니다.
데이터는 브라우저 localStorage에 저장돼서 새로고침해도 유지됩니다.
 
## 실행 방법
 
```bash
git clone https://github.com/cocainedentist/git-quest.git
cd git-quest
npm install
npm run dev
```
 
