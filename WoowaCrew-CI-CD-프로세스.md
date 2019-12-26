# WoowaCrew CI/CD 프로세스

## Architecture

현재 Jenkins CI용 EC2와 배포용 EC2 2개를 사용하고 있습니다.

CI용 EC2는 docker를 활용하여 Jenkins를 실행하고 있습니다. (포트 8080)

배포용 EC2는 mysql을 docker로 띄워 사용하고 있습니다. 단, 저희 애플리케이션은 도커 컨테이너로 띄우지 않고 EC2에서 jar를 그대로 띄워주고 있습니다.

## 배포 방법

release 브랜치에 새롭게 push 되었을 때 다음과 같은 작업으로 CI/CD가 진행됩니다.

1. Jenkins의 woowacrew-prod가 변화를 감지하여 작동한다.
2. woowacrew-prod에서 woowacrew 프로젝트의 release 브랜치 소스코드를 build한다.
3. build해서 도출된 jar 파일을 배포용 EC2의 `/home/ubuntu/woowacrew/app`위치에 전달한다.
4. 배포용 EC2의 `/home/ubuntu/woowacrew`에 위치한 배포용 스크립트인 `deploy.sh`를 실행하여 jar를 배포한다.

## 설정파일 관리

DB url, username, password, github oauth id, secret 등은 github에 공개하면 보안상 문제가 생길 수 있는 민감정보이다.

Spring에서 
