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
