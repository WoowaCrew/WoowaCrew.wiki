### 패키지 구조
- 패키지는 기능별로 가져가며, 최대한 1명이 하나의 패키지를 건드리는 것으로 진행하자

### Dto
- 클래스명 뒤에 Dto를 붙여서 Dto임을 명시하자
 - ex) ArticleRequestDto, ArticleResponseDto

### URL 형식은 REST API를 원칙으로 한다.
- [관련 자료](https://www.slipp.net/wiki/pages/viewpage.action?pageId=12878219)

### Controller Method Naming
- [관련 자료](https://www.slipp.net/questions/79)

### 테스트
- 만약 도메인에 비즈니스 로직이 있을 시 해당 테스트를 최우선적으로 진행한다.
- 인수테스트는 WebTestClient로 진행
- Controller 이외의 테스트는 가능하면 mockTest로 진행