# Spring rest docs
처음에는 테스트만 작성하면 그냥 문서가 알아서 만들어지는 것으로 생각했다.

하지만 테스트는 Spring Rest Docs의 정확성을 검증해주는 쪽에 가까웠다.

테스트가 통과해야 그 api에 대한 문서 작성이 가능하다고 보면 된다.

테스트가 통과하면 .adoc 형태의 문서화 조각들이 생성되는데 이 조각들을 바탕으로 자기의 프로젝트 문서를 구성하는 방식으로 동작한다.

작성 방식이 비교적 간단하여 mockMvc를 활용했다.

## 설정
``` bash
plugins {
    id 'org.springframework.boot' version '2.2.2.RELEASE'
    id 'io.spring.dependency-management' version '1.0.8.RELEASE'
    id 'org.asciidoctor.convert' version '1.5.9.2' //asciidoctor 플러그인 설정
    id 'java'
}

group = 'com.yk1028'
version = '0.0.1-SNAPSHOT'
sourceCompatibility = '1.8'

repositories {
    mavenCentral()
}

ext {
    set('snippetsDir', file("build/generated-snippets")) // snippet이 생성될 경로 설정
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

    runtimeOnly 'com.h2database:h2'

    testImplementation('org.springframework.boot:spring-boot-starter-test') {
        exclude group: 'org.junit.vintage', module: 'junit-vintage-engine'
    }
    testImplementation 'org.springframework.restdocs:spring-restdocs-mockmvc' //mockmvc 사용을 위한 설정
    
    asciidoctor 'org.springframework.restdocs:spring-restdocs-asciidoctor' // (1)
}

test {
    useJUnitPlatform()
    outputs.dir snippetsDir //snippet 디렉토리를 출력으로 구성
}

asciidoctor {
    inputs.dir snippetsDir //snippet 디렉토리를 입력으로 구성
    dependsOn test  // 문서가 작성되기 전에 테스트가 실행되되어야 한다.
}

bootJar {
    dependsOn asciidoctor // bootJar가 실행되기 전에 문서가 작성되어야 한다.
    from("${asciidoctor.outputDir}/html5") {
        into 'static/docs' //생성된 문서를 jar의 static/docs에 복사한다.
    }
}
```
(1) : asciidoctor에서 `build/generated-snippets`에 있는 snippet을 인식할 수 있게 해준다. 3번에서 생성할 프로젝트 문서 상단에 `:snippets: ../../../build/generated-snippets` 이와 같은 경로를 설정해줘도 된다.

## 테스트 작성
정상적인 테스트 코드를 작성하면 build/generated-snippets 아래에 .adoc 형태의 코드가 생성된다.
### Example
``` java
@WebMvcTest(PostApiController.class)
@AutoConfigureRestDocs
public class PostApiControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockBean
    private PostService postService;

    @Test
    void find() throws Exception {
        Post post = new Post("title", "content");

        given(postService.findById(1L)).willReturn(post);

        ResultActions result = mockMvc.perform(
                get("/api/posts/1")
        );

        result.andExpect(status().isOk())
                .andDo(document("post",  //document : snippet으로 생성할 정보 (document("snippet 저장할 폴더명") 만 있어도 문서는 생성된다.)
                        responseFields(  // 필드에 대한 설명 작성 (option)
                                fieldWithPath("title").type(JsonFieldType.STRING).description("제목"),
                                fieldWithPath("content").type(JsonFieldType.STRING).description("내용")
                        )));
    }
}
```

## 프로젝트 구성
`src/docs/asciidoc` 디렉토리를 생성한 후 그 아래에 문서화 할 기본 .adoc 파일을 만든다. (보통 index.adoc, api-guide.adoc으로 명명한다.) 

그러면 기본 .adoc파일에서 snippet들을 아래와 같이 참조할 수 있다.

이제부터는 snippet들을 활용해서 .adoc 문법을 참고하여 자신이 원하는데로 문서화하면 된다.

[asciidoc 문법](https://narusas.github.io/2018/03/21/Asciidoc-basic.html#text_formating)

intellij 에서 .adoc 플러그인을 설치하면 약간 더 작성하기 편하다.

### Example
``` adoc
= Test REST API Docs

== Post
- curl-request
include::{snippets}/post/curl-request.adoc[]
- http-request
include::{snippets}/post/http-request.adoc[]
- http-response
include::{snippets}/post/http-response.adoc[]
```

## 문서 확인
jar 안에 문서가 생성되기 때문에 intellij를 통해 프로젝트를 실행시키는것이 아니라 직접 build후 jar를 실행시켜야 한다.

### shell
``` shell
./gradlew clean build
java -jar build/libs/*.jar
```

`http://localhost:8080/docs/api-guide.html` 경로로 페이지에 접근할 수 있다.(api-guide.adoc 생성한 경우)

## 문서를 추가 작성하려면?
MockMVC 테스트 작성 → api-guide.adoc에 만들어진 snippets으로 추가 작성

## 추가 고려사항
### Spring Security with mockMvc
`excludeFilters`로 인증 필터 제거후 그냥 임시 user로 security를 통과하도록 구성

임시 유저는 `SpringSecurityContextHolder`에 직접 넣어줬다.
``` java
@WebMvcTest(controllers = ArticleApiController.class,
        excludeFilters = {@ComponentScan.Filter(type = FilterType.REGEX, pattern = "woowacrew.security.*")})
@AutoConfigureMockMvc(addFilters = false)
@AutoConfigureRestDocs
public class ArticleApiControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockBean
    private ArticleService articleService;

    private UserContext userContext;

    @BeforeEach
    void setUp() {
        userContext = new UserContext(1L, "12345", "woowa", UserRole.ROLE_CREW);
        SecurityContextSupport.updateContext(userContext); //SecurityContextSupport는 SpringSecurityContextHolder에 객체를 넣어주는 util class
    }

...
```

### PathParameter 사용시
RestDocumentationRequestBuilders 사용해서 document를 활용해야 한다.

``` java
...
@Test
    void show() throws Exception {
        ArticleResponseDto articleResponseDto = generateArticleResponseDto(1L, "title", "content");

        given(articleService.findById(1L)).willReturn(articleResponseDto);

        mockMvc.perform(
                RestDocumentationRequestBuilders.get("/api/articles/{articleId}", 1L)) //RestDocumentationRequestBuilders 사용 부분
                .andExpect(status().isOk())
                .andDo(document("article/show",
                        getDocumentRequest(),
                        getDocumentResponse(),
                        pathParameters(
                                parameterWithName("articleId").description("조회할 게시글 id")
                        ),
                        articleResponseDtoSnippets));
    }
...
```