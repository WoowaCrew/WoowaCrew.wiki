# Woowacrew에 사용했던 Docker 개념 및 사용법

## Docker 설치

### mac OS에서 도커 다운로드
mac 다운로드는 다음 링크를 참고 부탁합니다.

[mac에서 도커 다운로드](https://docs.docker.com/docker-for-mac/install/)

### Ubuntu에서 도커 다운로드

현재 Woowacrew는 ubuntu OS를 가진 EC2 인스턴스를 사용하고 있다. Docker를 다운로드하는 방법은 다음 2가지 방법이 있다.

1. docker 저장소 사용 (공식문서 추천!)

2. snap 사용

> 단, snap으로 설치하는 docker는 더이상 docker에 의해 관리되지 않으므로 학습용이 아니라면 1번 방법을 추천!

`snap install docker`로 간단히 도커를 설치할 수 있다. 이때, `18.06.1-ce`버전으로 도커가 설치된다.

## Docker 기본 CLI 정리