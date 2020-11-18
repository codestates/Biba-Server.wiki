## Team Rules

### Issue sharing format

#### Title: [Page Name] \<Detail\>
+ Page Name: 작업과 관련한 페이지 명시
+ Detail: 요약 설명

#### Body(issue template과 동일합니다)

> ### ISSUE
> - Group: `Client` `Server` `SR`
> - Type: `in progress` `feature` `update` `delete` `deploy` `bug`
> 
> 1. detail
> 2. detail
> 3. detail
>
<br/><br/>
### Label categories
+ C: consumed time(C: 00h)
+ E: estimated time(E: 00h)
+ L: location(client, server, database, github)
+ R: requirement level(bare minimum, advanced, nightmare)
+ T: type(feature, latest, bug, deployment, SR, reflection)
+ X: others(urgent 등)
<br/><br/>

### PR format
+ Title: [Page Name] - \<Type\> + \<Detail\>

  + Page Name: 작업과 관련한 페이지 명시
  + Type: In progress, Feature, Update, Delete, Deploy 중 선택
  + Detail: 요약 설명
+ Body: 관련있는 issue 링크
<br/><br/>

### Commit message format
+ Title: \<Type\> + \<Detail\>

  + Type: In progress, Feature, Update, Delete, Deploy 중 선택
  + Detail: 요약 설명
+ message(not mandatory):
  + `content/component`: description(무엇을 + 이유)
<br/><br/>

### Branch name format
+ \<Page Name\> - \<Type + Detail\> - \<Date\>

  + Page Name: 작업과 관련한 페이지 명시
  + Type: In progress, Feature, Update, Delete, Deploy 중 선택
  + Detail: 요약 설명
  + Date: 생성일 명시(월+일, 4 digits)  
    &nbsp; &nbsp; - eg. `Login-UpdateSocialLogin-1012`
<br/><br/>

### 변수명
+ Camel Case (eg. clientLogin)
<br/><br/>

### 파일 & 생성자명
+ Pascal Case (eg. ClientSide)
<br/><br/>

### Node & npm Version
+ Node: v12.19.0
+ npm: v6.14.8
<br/><br/>

### lint & prettier
+ recommended & v5.6
<br/><br/>

### Tools
+ Notion
+ Github - including Projects & Wiki
+ Slack
+ Figma
+ dbiagram
+ GitBook
+ Draw.io
<br/><br/>