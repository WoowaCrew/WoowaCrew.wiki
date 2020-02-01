# WoowaCrew

> 우아한테크코스 크루들의 소통 공간을 제공하기 위한 서비스 입니다.

### 로그

- `19.11.26 ~ 19.12.27` 우아한테크코스 1기 레벨4 프로젝트 주제로 선정되어 팀 프로젝트로 진행합니다.
- `19.12.27 ~ 진행중` Vue.js를 적용하면서 프론트 전체를 변경 합니다.

### 크루 소개

> 가나다 순으로 정렬 합니다.

1기 { [김효재 (효오)](https://github.com/hyojaekim), [박경철 (철시)](https://github.com/pkch93), [반선호 (쉐이크반)](https://github.com/vsh123), [송원근 (히브리)](https://github.com/yk1028), [정현수 (지노)](https://github.com/hyunssooo) }

1기 신입 { [전성모 (마틴)](https://github.com/oeeen) }

### 기술 스택

```
Backend : SpringBoot 2.1.6.RELEASE
Frontend : Vue.js
Database : MySQL 8.0.18
AWS : EC2
Source version control : Git
Repository : Github
Issue tracker : Github Issues
```

### 빌드 방법

- WoowaCrew는 WEB/WAS 분리없이 통해 서버를 배포하고 있습니다.

1. 프로젝트 안의 `frontend`폴더 안에서 Front관련 작업을 진행합니다.
2. frontend 작업이 끝나면 빌드(`npm run build`)를 통해 `src/main/java/resources/static`안에 빌드된 정적파일들이 저장이됩니다.
3. 그 후 SpringBootApplication 실행을 통해 어플리케이션을 구동합니다.

### 규칙

1. 브랜치 전략은 [해당 링크](http://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)를 참고 합니다.
2. 모든 커밋은 [Udacity Git Commit Message Style Guide](https://udacity.github.io/git-styleguide/)를 따릅니다.
3. 이슈는 [칸반보드](https://github.com/WoowaCrew/WoowaCrew/projects)에 등록 합니다.
3. PR은 모든 테스트가 통과 해야 하며, 1명 이상의 리뷰가 필요 합니다.

### 현재 제공하는 기능(2020.02.01 기준)
- 게시판
```
  - 자유게시판 
    - 우아한테크코스의 모든 인원과 자유롭게 소통하기 위한 게시판입니다.

  - 크루게시판
    - 우아한테크코스의 동기들만 볼 수 있고 서로의 비밀스러운 이야기를 하는 공간입니다.(코치님들도 못봐요~)

  - 피드게시판
    - 우아한테크코스의 인원들의 블로그 포스팅을 볼 수 있습니다!
```

- 댓글
```
  - 자유게시판 댓글
```

- 검색
```
  - Google 검색 (검색어 저장)
  - 검색어 순위
```

- 관리자
```
  - 유저 승인
    - 우아크루는 우아한테크코스를 위해 만들어진 사이트입니다. 
      그러므로 처음 가입한 인원들은 관리자를 통해 크루여부 확인 후 서비스를 이용할 수 있습니다.

  - RSS 등록
    - 우아한테크코스 인원들의 블로그 사이트드를 등록하고 관리하는 곳입니다. 
      등록된 블로그의 글은 피드게시판에서 확인할 수 있습니다.

  - 크루 관리
    - 크루들의 권한 및 기수 오기입 등을 수정할 수 있습니다.
```

### 진행중인 기능

- 익명게시판 및 승인 (`프론트 진행`)
- 슬랙공지사항 (`프론트, 백엔드 진행`): 백엔드 (저장 기능 완료)
- 게시판 검색 (`프론트 진행`)
- 검색어 순위 (`배치잡`)
- 생일 (`백엔드 진행`): 프론트 완료
- 댓글 (`나머지 게시판 백엔드 진행`)