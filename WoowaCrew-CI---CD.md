# WoowaCrew CI

> WoowaCrew 프로젝트에 적용한 CI 관련 문서

## 최종 목표

1. develop 브랜치로 날아오는 PR에 대해 test, 테스트 커버리지, 코드 컨벤션 등을 검사하여 팀의 기준에 부합하지 않으면 반려 / 부합하면 팀원 간 코드리뷰 적용

2. release 브랜치에 변화가 감지되면 ( push, merge 등 ) Jenkins가 이를 감지하여 테스트, 빌드, 배포 수행

### CI 목표 구조

![CI 목표 구조](https://user-images.githubusercontent.com/30178507/70758858-a25cc280-1d87-11ea-840c-197c6c1430a9.png)

## 현실

> 2019.12.13 (금) 기준

단, Jenkins와 Docker에 대한 이해가 부족했고 PR 브랜치 감지 문제, 브랜치 배포 과정에서 Jenkins 컨테이너가 빌드하여 생성하는 jar 파일을 어떻게 배포할 지에 대한 의문이 듬.

현재는 Jenkins 컨테이너 내부에 jar 파일을 8000 포트로 배포한 후 EC2 컨테이너의 80 포트와 매핑하여 배포하는 중.

이 경우 Jenkins 컨테이너에 문제가 발생하여 컨테이너를 종료하더라도 배포된 jar 파일이 종료되는 문제가 발생한다.

이를 해결하기 위해 docker-compose, docker volume, network에 대한 학습이 필요해보임.

### 현재 구조

![스크린샷, 2019-12-13 09-13-40](https://user-images.githubusercontent.com/30178507/70759187-e2707500-1d88-11ea-97db-2cae52b4285e.png)

### 감사의 말

![스크린샷, 2019-12-13 09-15-43](https://user-images.githubusercontent.com/30178507/70759262-2b282e00-1d89-11ea-9749-d7c0b8e7de80.png)
