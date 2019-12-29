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

### 배포 참고

1. EC2-WoowaCrew-CI EC2 인스턴스는 `woowacrew_ci`라는 이름의 docker 컨테이너가 동작해야 CI가 작동한다. 또한 `woowacrew_ci` 이름의 volume을 매핑하여 사용하고 있다.
2. EC2-WoowaCrew-dev EC2 인스턴스는 배포용 인스턴스이다. 해당 EC2 인스턴스는 `woowacrew_db`라는 이름의 docker 컨테이너가 동작하고 있다. `woowacrew_db`는 `mysql:8.0.18` 이미지를 사용하였으며 해당 컨테이너가 동작하지 않으면 `production` 프로파일로 WoowaCrew 앱이 동작할 수 없다.
3. WoowaCrew 앱은 Docker 컨테이너화하지 않고 EC2-WoowaCrew-dev 에서 jar를 실행하는 형태로 배포하고 있다.

## 설정파일 관리

DB url, username, password, github oauth id, secret 등은 github에 공개하면 보안상 문제가 생길 수 있는 민감정보입니다.

이 정보들을 보안상 문제가 되지 않게 감추는 방법을 다음과 같이 생각해보았습니다.

1. spring cloud config

[공식문서 참고](https://cloud.spring.io/spring-cloud-config/multi/multi__spring_cloud_config_server.html)

[사용 블로그 참고](https://cheese10yun.github.io/spring-cloud-config/)

config용 repo를 따로 두어 설정용 파일을 관리하는 방법.

한 번은 해보고 싶은 방법이지만 해본적이 없고 시간상 적절하지 않다고 판단하여 인덱스만 잡아둠.

2. 환경변수 적용

application.yml에서 시스템에 설정된 환경변수를 읽을 수 있도록 지원합니다.

[환경변수 적용 참고](https://stackoverflow.com/questions/23027315/does-application-yml-support-environment-variables)

이 방법을 우선적으로 적용하려 했으나 무슨이유인지 환경변수를 적용하지 못하는 문제가 발생했습니다.

현재 생각나는 이유는 jar를 만들때 환경변수가 적용되어야하기 때문으로 파악하고 있습니다.

3. CI 프로세스 적용 시 민감 정보를 설정하는 파일을 함께 관리

현재 이 방법을 사용하고 있습니다.

현재 CI용 EC2에서 docker를 활용하여 Jenkins를 실행하고 있습니다. 여기서 docker volume을 활용하여 Jenkins가 소스코드를 작업하는 공간에 민감 정보를 담고 있는 `application-production.yml`과 `github.yml`을 관리하는 방법입니다.

![](https://user-images.githubusercontent.com/30178507/71402405-1e9cb300-2670-11ea-9125-a6cfa52c2cdc.png)

위와 같이 jenkins의 woowacrew-prod job을 관리하는 workspace에 `application-production.yml`과 `github.yml`을 관리하고 있습니다.

이를 통해 woowacrew-prod 잡이 빌드할 때 `application-production.yml`과 `github.yml`을 함께 jar에 빌드하여 production 관련 설정을 적용할 수 있게 됩니다.
