# 커밋 메시지 규칙
커밋 메시지는 제목과 본문으로 나누어 집니다. 한 줄만 작성해도 설명이 충분하다면 제목만으로도 괜찮습니다. <br />
하지만 어떤 변경 사항이 있는지 맥락과 설명이 필요하다면 본문을 작성할 수 있습니다. 다음은 제목과 본문을 작성하는 규칙입니다.

1. 제목과 본문을 한 줄 띄워 분리해 주세요.
2. 제목은 영문 기준 50자 이내로 적어주세요.
3. 제목 첫글자를 대문자로 적어주세요.
4. 제목 끝에 . 는 금지합니다.
5. 제목은 명령어로 작성합니다.
6. 본문은 50자마다 줄을 바꿔주세요.
7. 본문은 어떻게 변경했는지 보다 무엇을 변경했는지, 왜 변경했는지에 맞추어 작성하세요.

- 예시
```
Feat: Add get data api function
!BREAKING CHANGE: change API arguments
```

# Lint 규칙
- semi-standard를 따릅니다.

주요 규칙
- space는 두 칸, 탭 사용 x
- var 는 사용하지 않습니다.
- 키워드 다음엔 스페이스 하나를 띄워주세요.
- 세미 콜론 사용을 허용합니다.

# 브랜치 이름 형식
|종류|사용패턴|특징|
|------|---|---|
|main	|main	|프로덕션 스냅샷 <br />  가장 최신의 배포된 버전
|dev	|dev	|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정
feature	|feature/이슈번호-이름 <br /> feature/1-branch-name |	dev에 병합
hotfix |	hotfix/이슈번호 hotfix/#911	|메인에 병합

![image](https://user-images.githubusercontent.com/66931635/159112320-39c8a63e-ce22-427a-8f9b-b242ee712185.png)

# PR 형식
- 코드 컨벤션을 잘 지켜주세요. 컨벤션 오류로 인한 불필요한 코멘트는 시간 낭비이기 때문에 지양하는 것이 좋습니다.

- 리뷰 가이드라인을 잘 작성해 주세요. 모든 코드 변경사항에는 의도가 필요합니다. <br />
의도치 않게 변경된 부분이 있다면 되돌려 놓아야 하고, 줄바꿈과 같이 아주 단순한 변경사항이라도 <br />
그 부분을 리뷰어가 볼 필요가 없다면 “Just line change” 와 같은 코멘트를 달아 명시하여 리뷰 시간을 줄여줄 수 있을 것입니다. <br />
또는 사용된 라이브러리 업데이트가 포함되었다면 해당 라이브러리의 릴리즈 노트 링크나 스크린샷을 첨부하는 것도 좋은 방법입니다. <br />

- 작업중, 리뷰 가능 여부를 잘 명시해 주세요. 아직 코드를 작성 중일 때에는 [WiP] (Work in Progress) 를 타이틀 앞에 추가하고,<br />
만약 작업이 끝났으면 이를 제거하고 review-needed 태그를 설정할 수 있습니다. <br />
한 번 작업을 마쳤다고 끝난 것이 아니기 때문에 리뷰를 반영하는 중에도 이 과정을 반복하여 명시해 주세요.<br />

- PR 제목
```
[Client] / #88 / edit: readme
```
- PR 본문
```
PULL_REQUEST_TEMPLATE 형식 준수
```

# Issue 형식
- Issue 제목
```
[title] / body
```

```
Issue template 형식 준수
```

# 변수이름 - Camel-case
- clientLogin

# 파일 & 생성자 이름 - Pascal-case
- ClientSide

# node & npm 버전
- Node v16.14.2 LTS
- NPM v8.5.0

# Client
- React v17.0.2
- Reduxjs/toolkit v1.8.1

# Server
- express v4.17.3
- sequelize v6.17.0