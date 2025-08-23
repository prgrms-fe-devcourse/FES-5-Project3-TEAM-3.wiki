## 🛠️ 기술스택
| 분류 | 도구 |
|--|--|
|프레임워크|Vite + React + TS|
|상태관리|Zustand|
|CSS|TailwindCSS|
|Router|react-router v7 데이터모드|
|코드규칙/스타일|ESLint+Prettier|
|애니메이션|gsap/framer|
|DB|supabase|
|alert|taostify|
|배포 서버|Vercel|


## 🛠️ 개발 convention

### 💭 Git 전략
|브랜치 구성|`main`-`dev`-`feature/bug...`|
|--|--|
|main merge 기준|큰 기능 개발완료 후 or bug fix 시|

### 📖 Repository 규칙
|규칙|세부사항|e.g.|
|--|--|--|
|브랜치 네이밍|`feat/컴포넌트 이름_개발한 사람 이름`|`feat/Header_EJ`|
|태그이름|`feat` : 기능<br/>`fix` : hotfix<br/>`chore` : 배포나 라이브러리 등<br/>`docs` : 문서작업(README)<br/>`style` : CSS 수정 또는 코드포맷만 변경<br/>`comment` : 코드 변경 없이 주석만 처리| |
|commit 규칙|브랜치 태그랑 동일하게 작성|`[feat]Header : 헤더제작`|
|PR 규칙|1️⃣ issue를 작게 나누고 issue 1개 해소될때마다 PR<br/>2️⃣ PR 올리기 전에 dev 최신본 pull 받아서 충돌병합하기<br/>3️⃣ Review는 최소 1인 승인 후 merge|

### 🔠 네이밍규칙
|종류|작성방법|
|--|--|
|클래스명|camelCase|
|컴포넌트명|PascalCase|

### 🔥 성능 기준
|규칙|세부사항|추가정보|
|--|--|--|
|코드 스플리팅 적용하기(lazy 처리)|1️⃣ hydrateFallback/Suspense <br/>&nbsp;&nbsp;&nbsp;&nbsp; -> spinner 컴포넌트로 분리<br/>2️⃣ 이미지처리 -> 스켈레톤 처리, error나면 default| |
|컴포넌트 분리 기준|1️⃣ 단일 책임 원칙<br/>&nbsp;&nbsp;&nbsp;&nbsp; (하나의 컴포넌트에서 하나의 일만 수행)<br/>2️⃣ 최대한 잘게 쪼개기 <br/>3️⃣ 스크롤 : 공통 컴포넌트로 만들기 <br/>4️⃣ 디자인 : 반응형 구현 -> 진행속도 보고 결정|<li>리스트 렌더링이 필요한 요소</li><li>2번 이상 다른 페이지에서 사용되는 요소</li><li>조건에 따라 다르게 처리해야하는 요소</li>|

### ⏰아침 스크럼(8:40Am)

|할 일|진행 상황 공유, 도움이 필요하면 빨리 요청하기|
|--|--|


### 🗂️ 폴더 구조

```
📁 public
 ├──📁 icon
 ├──📁 image
📁 src
 ├──📁 @types
 |   └──📁 global.d.ts
 ├──📁 supabase
 |   └──📁 database.types.ts
 ├──📁 assets
 ├──📁 component
 ├──📁 data # 데이터 사이즈 보고 supabse에 올릴지 결정하기
 ├──📁 pages
 ├──📁 hook
 ├──📁 router
 ├──📁 styles
 └──📁 utils

```