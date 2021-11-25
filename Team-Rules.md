## 1. 🌈 시간 규칙

1. **의무적으로 연락 가능 시간**     
   오전 9시 ~ 오후 9시    
   (점심 시간 오후 12시 ~ 1시, 저녁 시간 7시 ~ 8시 제외)
  

2. **회의 시간** (회의는 최대 2시간)    

|요일|프론트엔드|백엔드|풀|
|:---:|:---:|:---:|:---:|
|월~금|오전 09:30|오전 10:30|오후 05:00|
|일| X | X | 오후 05:00 |



## 2. 🌈 커뮤니케이션, 생활
    
1. **생성된 게더타운, 디스코드에서 커뮤니케이션**
    
2. **이슈(혹은 에러) 발생시 따로 Notion에 작성**
    * 모두와 함께(혹은 백엔드와 프론트엔드 사이에) 토의해야하는 이슈는 팀장에게 먼저 말을 한 후, 일정을 조정한다.
    * 이슈는 Error Handling Card에 어떤 파일에, 어떤 방식으로 일어났으며 원인은 무엇이었는지 최대한 상세하게 작성하도록 한다. 
    * 모두 함께 토의하지 않다 하더라도 Notion에 작성하여 해당 내용을 모두가 공유한다.
    
3. **팀장은 9시에 KPT 를 팀원에게 공유하고 컨펌을 받은 후 제출한다**
    
4. **회의 시간에 지각할 경우(오전 9시, 오후 5시) 1분에 1만원 벌금을 낸다**
    * 벌금은 이후에 회식 비용 사용한다
    
5. **의견 충돌시**
    * 각자 의견의 근거를 명확하게 제시한다
    * 근거를 바탕으로 각자 고민의 시간을 갖는다
    * 다수결에 따라서 가장 많은 사람이 동의한 의견을 채택한다
    * 2:2의 상황이 나온 경우, 해당 기능의 담당자가 선택한 의견으로 존중한다
    
6. **5시 회의 이후에는 다함께 DevLog를 작성한다**

## 3. 🌈 코드 작성 규칙

### 1. Lint 규칙

- Lint 규칙
    1. **VScode 설정**
        - VSC Settings ⇒ Format on save ⇒ check true
        - VSC Settings ⇒ Tab size ⇒ 2
    
    1. **.prettierrc**
        
        ```jsx
        {
          "singleQuote": true,
          "printWidth": 100,
          "jsxSingleQuote": true
        }
        ```
        
    
    1. **.eslint**
    
    ```jsx
    {  "parser": "babel-eslint",  "parserOptions": {    "ecmaVersion": 6,    "sourceType": "module",    "ecmaFeatures": {      "jsx": true    }  },  "plugins": ["react", "import", "node", "promise", "standard", "react-hooks"],  "settings": {    "react": {      "createClass": "createReactClass",      "pragma": "React",      "version": "detect"    }  },  "env": {    "browser": true,    "node": true,  },  "extends": [    "eslint:recommended",    "plugin:react/recommended",  "plugin:prettier/recommended"],  "rules": {    "react-hooks/rules-of-hooks": "error",    "react-hooks/exhaustive-deps": "warn",    "no-console": "error"  }}
    ```
    

### 2. 버전 관리

- Node.js / npm 버전
    1. **Node.js, Npm 버전**
        - Node.js : 16.13.0
        - NPM : 8.1.0    

### 3. 이름 규칙
- 컴포넌트명 : 기능에 따른 컴포넌트명 파스칼케이스( SignUp.jsx )
- 디렉토리명 : 카멜케이스로 통합( mainPage )
- 변수명 : camelCase 사용
    * 단, API 요청시 kebab-case 사용
    

## 4. 🌈 Git flow 규칙
### 1. 커밋 메시지

- 커밋 메시지 규칙
    ```
    // 예시
    git commit -m '[Feat] Set README.md' -m 'README.md 파일 생성'
    ```
    
    1. Commit 제목 첫 시작은 [Feat], [Style], [Refact], [Chore] 중 하나를 사용한다    
      - [Feat]: 새로운 기능에 대한 커밋일 때
      - [Style]: 코드 스타일이나 포맷 등과 관련된 커밋일 때
      - [Refact]: 리팩토링과 관련된 커밋일 때
      - [Chore]: 그 외 자잘한 커밋일 때
        
    2. 그 다음에는 명령어를 작성한다
      - Create: 새로운 코드 / 기능을 생성
      - Update: 코드 수정
      - Delete: 삭제
      - Set: 환경 설정 (디렉토리, 파일, 파일 삭제 등)
    

    3. 제목은 영문 기준 50자 이내로 작성한다.
    5. 제목 끝에 `.` 는 금지한다.
    6. 본문은 50자마다 줄을 바꾼다.
    7. 본문은 **어떻게 변경했는지** 보다 **무엇을 변경했는지**, **왜 변경했는지** 에 초점을 맞춘다.

### 2. issue 템플릿 규칙

- issue 제목
```
[title] / body
```
    
- issue 템플릿 규칙 (코드스테이츠가 제공하는 룰에 따름)
    
```
### Issue 타입(하나 이상의 Issue 타입을 선택해주세요)
-[] 기능 추가
-[] 기능 삭제
-[] 버그 수정
-[] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 상세 내용
ex) Github 소셜 로그인 기능이 필요합니다.

### 예상 소요 시간
-[] `0.5h`
-[] `1h`
-[] `1.5h`
-[] `2h`
-[] `2.5h`
-[] `3h`

### 라벨
- 예상 소요 시간: `E: 1h`
- 그룹: `client`, `server`
- 긴급도: `High`, `Middle`, `Low`
```    
     

### 3. Merge는 회의 시간에만 진행
 
* 회의 시간에 merge를 한다
    merge 횟수를 늘려 merge 후 배포하다 발생하는 문제 해결을 위해 봐야하는 코드 양을 줄인다.
    - 처음 KBT 컨펌을 받기 위해 모이는 9시~9시 30분 사이에 merge
    - 풀 회의를 진행하는 오후 5시에 merge
     
* merge 진행 시 코드 작성 금지
    - 머지 진행 중에는 Notice 로 공지를 올린다.
    - 끝났을 때도 마찬가지로 공지를 올린다.
    


### 4. 브랜치 이름 형식

**브랜치 이름 형식**

|종류|사용패턴|특징|
|:---:|:---:|:---:|
|main|main|배포를 위한 브랜치. 실제 Production|
|dev|dev|production 전 기본 브랜치|
|feature| feature/[클라이언트: c, 서버: s, 데이터베이스: d + '본인 id값']/기능명 | PR로 dev에 병합 |
|hotfix|hotfix/이슈번호|main에 병합|
    

### 5. PR 형식

- PR 형식 (코드 스테이츠에서 제공한 룰에 따른다.)
```
### PR 타입(하나 이상의 PR 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/login -> dev

### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다.    
    결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.
```