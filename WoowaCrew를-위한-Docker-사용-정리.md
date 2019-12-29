# Woowacrew에 사용했던 Docker 개념 및 사용법

## Docker 설치

### mac OS에서 도커 다운로드
mac 다운로드는 다음 링크를 참고 부탁합니다.

[mac에서 도커 다운로드](https://docs.docker.com/docker-for-mac/install/)

### Ubuntu에서 도커 다운로드

현재 Woowacrew는 ubuntu OS를 가진 EC2 인스턴스를 사용하고 있다. Docker를 다운로드하는 방법은 다음 2가지 방법이 있다.

1. docker 저장소 사용 (공식문서 추천!)

Docker Community Edition을 설치하기 위해서는 다음과 같은 방법을 사용할 수 있다.

1. 도커 저장소 사용하기
참고: [https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository)
2. `.deb` 파일로 설치하기
3. 자동화 스크립트 사용하기

이 중 공식문서에서 가장 추천하는 방법은 1번이다. 여기서는 1번 방법만을 알아본다.

- repository update

도커를 먼저 설치하기 전에 docker repository를 설치해야한다. 그래야 해당 repository에서 Docker를 설치, 업데이트 할 수 있다.

1. apt 패키지 업데이트
```
sudo apt-get update
```

2. apt가 https를 통해 docker를 설치할 수 있도록 각종 패키지 설치

```
sudo apt-get install \
	apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common 
```

3. Docker 공식 GPG 키를 등록

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

4. docker 다운로드를 위한 저장소를 등록한다.

```
sudo add-apt-repository \
	"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
	$(lsb_release -cs) \
	stable"
```

만약 stable이 아닌 nightly나 test를 사용하고 싶다면 마지막 줄을 원하는 버전으로 바꾸면 된다.
stable & nighty & test 참고: [https://docs.docker.com/install/](https://docs.docker.com/install/)

※ lsb_release

`lsb_release -cs`는 현재 ubuntu에 대한 ubuntu 배포판 이름을 반환하는 command이다. 보통은 `xenial`이지만 만약 `Linux Mint Tessa`와 같은 경우 `bionic`을 사용해야한다.

## docker 설치

1. apt 패키지 업데이트

```
sudo apt-get update
```

2. 최신버전의 Docker Engine과 containerd 설치

```
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

위 과정을 거치면 최신버전의 도커가 설치된다.

2. snap 사용

> 단, snap으로 설치하는 docker는 더이상 docker에 의해 관리되지 않으므로 학습용이 아니라면 1번 방법을 추천!

`snap install docker`로 간단히 도커를 설치할 수 있다. 이때, `18.06.1-ce`버전으로 도커가 설치된다.

## Docker 기본 CLI 정리

> Woowacrew를 가동하기 위한 기본 도커 CLI

1. `docker run <image:tag>`

docker run은 컨테이너를 실행하기 위한 방법이다. 기존에 있는 이미지나 만약 로컬에 이미지가 없다면 dockerhub에서 해당 이미지를 찾아 실행한다.

※ woowacrew_db 실행 `mysql:8.0.18`

```
sudo docker run -d -p 3306:3306 \
	--name woowacrew_db \
	-e MYSQL_ROOT_PASSWORD=<root 패스워드> \
	-e MYSQL_USER=<user> \
	-e MYSQL_PASSWORD=<password> \
	-e MYSQL_DATABASE=<db명> \
	mysql:8.0.18
```
위와 같이 실행할 수 있다. 이때 `-d`, `-p`, `-e` 등의 옵션이 사용되었다.

- `-d`

해당 컨테이너를 백그라운드에서 실행하는 옵션.

- `-p`

host의 포트와 컨테이너 내부의 포트를 매핑하는 옵션. `-p` 옵션으로 컨테이너 내부 포트를 연결하지 않으면 네트워크적으로 접근하기 어려우므로 host의 포트와 연결하는 옵션. `-p 3306:3306`은 컨테이너 내부의 3306과 host의 3306을 매핑한다는 의미이다. (전자가 host 포트, 후자가 컨테이너 내부 포트)

- `--name`

컨테이너에 이름을 부여하는 옵션. 이름을 부여하지 않으면 임의로 컨테이너 이름을 부여하므로 기억할 수 있는 이름을 부여하는 것이 좋다.

- `-e`

컨테이너에 환경변수를 부여하는 옵션. 각 이미지마다 적용되는 환경변수가 따로 있을 수 있으므로 확인하고 사용하는 것이 좋다.

mysql image 참고: [https://hub.docker.com/_/mysql](https://hub.docker.com/_/mysql)

2. `docker exec`

외부에서 도커 컨테이너에 직접 명령을 실행하기 위한 명령이다. 주로 docker 컨테이너의 bash에 접근하기 위해 사용했다.

```
sudo docker exec -it woowacrew_db bash
```

위 같은 명령으로 woowacrew_db 컨테이너의 bash 셀에 접근할 수 있다. woowacrew_db는 mysql 컨테이너이므로 mysql cli를 직접 실행할 수 있다.

여기서도 `-i`와 `-t`옵션을 사용했다.

- `-i`, `--interactive`

명령을 일회성으로 주는 것이 아니라 STDIN을 계속 유지하여 사용할 수 있도록 만드는 옵션. 쉽게 설명하기 어렵네요 ;; 현재 터미널에서 도커 컨테이너를 다룰 수 있도록 만드는 옵션이라고 일단 이해하면 편할 것 같아요 :)

- `-t`, `--tty`

pseudo-TTY를 할당하는 옵션

3. `docker start`

정지된 docker 컨테이너를 실행하는 옵션.

```
sudo docker start woowacrew_db
```

위 명령으로 woowacrew_db를 실행할 수 있다.

4. `docker ps`

현재 실행중인 도커 컨테이너를 확인할 수 있는 명령.

`-a` 옵션으로 정지된 컨테이너까지 모두 확인할 수 있다.

