### 유저 Role 설정

Degree (기수를 관리하는 엔티티 클래스)
> 현재 수정 가능한 기수의 범위는 0 또는 1이다.

* Degree.NONE_DEGREE (0) : 기수가 없는 경우 & 기본 생성시 부여되는 기수
* (1) : 우테코 1기
* (2) : 우테코 2기
* ... 

기수가 늘어나면 아래처럼 데이터를 추가한다.
* resources -> data.sql

```
INSERT INTO DEGREE (id, number) VALUES (1, 0)
```
