# Spring Security In WoowaCrew

### build.gradle
```java
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.thymeleaf.extras:thymeleaf-extras-springsecurity5:3.0.4.RELEASE'
    testImplementation 'org.springframework.security:spring-security-test'
```
## Spring Security Flow

Spring Security는 다음과 같이 필터체인을 이용하여 사용자의 요청에 대해서 처리 및 응답한다.

![](https://user-images.githubusercontent.com/32254689/70496178-144bc680-1b52-11ea-897a-76148d764235.png)

또한 Spring Security의 기본적인 필터체인들은 다음과 등록되어 있다.
```
    1. SecurityContextPersistenceFilter
    
    SecurityContextRepository 에서 SecurityContext 를 로딩하거나 SecurityContextRepository 로 SecurityContext 를 저장하는 역할을 한다.SecurityContext 란 사용자의 보호및 인증된 세션을 의미한다.
    
    2. LogoutFilter
    
    로그아웃 URL(디폴트 값 : /j_spring_security_logout) 로의 요청을 감시하여 해당 사용자를 로그아웃 시킨다.
    
    3. UsernamePasswordAuthenticationFilter
    
    아이디와 비밀번호를 사용하는 폼기반 인증 요청 URL(디폴트 값: /j_spring_security_check) 을 감시하여 사용자를 인증하는 역할을 한다. 
    
    4. DefaultLoginPageGeneratingFilter
    
    폼또는 OpenID 기반 인증을 위한 로그인폼 URL(디폴트 값: /spring_security_login)을 감시하고 이와 관련된 로그인폼을 생성한다.
    
    5. BasicAuthenticationFilter
    
     HTTP 기본 인증 헤더를 감시하여 처리한다.
    
    6. RequestCacheAwareFilter
    
    로그인 성공 후, 원래 요청 정보를 재구성하기 위해 사용된다.
    
    7. SecurityContextHolderAwareRequestFilter
    
    HttpServletRequestWrapper 를 상속한 SecurityContextHolderAwareRequestWapper 클래스로 HttpServletRequest 정보를 감싼다. SecurityContextHolderAwareRequestWrapper 클래스는 필터 체인상의 다음 필터들에게 부가정보를 제공한다.
    
    8. AnonymousAuthenticationFilter
    
    이 필터가 호출되는 시점까지 사용자 정보가 인증되지 않았다면 인증토큰에 사용자가 익명 사용자로 나타난다.
    
    9. SessionManagementFilter
    
    이 필터는 인증된 사용자와 관련된 모든 세션을 추적한다.
    
    10. ExceptionTranslationFilter
    
    이 필터는 보호된 요청을 처리하는 중에 발생할 수 있는 예외를 위임하거나 전달하는 역할을 한다.
    
    11. FilterSecurityInterceptor
    
    이 필터는 AccessDecisionManager 로 권한부여 처리를 위임함으로써 접근 제어 결정을 쉽게해준다.
    
    
    
    출처: https://springsource.tistory.com/80 [Rednics Blog]
```

### WoowaCrew Authorization Flow

**WoowaCrew는 `3. UsernamePasswordAuthenticationFilter` 앞에 `SocialLoginFilter` 를 두어 Oauth인증 절차를 수행한다.**

전체적인 흐름은 다음과 같다.

![](https://user-images.githubusercontent.com/32254689/70496230-3e04ed80-1b52-11ea-8271-182766f07070.png)

    1. 사용자가 /login/github으로 접속 요청을 한다.
    
    2. 어플리케이션(WoowaCrew) client_id를 포함한 github authorize(Gtihub Auth Server)의 Redirect Url을 리턴한다.
    
    3. 사용자가 Github Auth Server에 가서 어플리케이션의 접근 권한 승인을 한다.
    
    4. Github Auth Server는 사용자에게 code와 함께 어플리케이션의 Redirect Url을 리턴한다.

![](https://user-images.githubusercontent.com/32254689/70496272-5e34ac80-1b52-11ea-8f98-ad9349d9fc8b.png)

    5. 사용자는 (4)의 Redirect Url로 code와 함께 요청을 한다.
    
    6. 어플리케이션은 (5)에서 받은 code와 client_secret을 통해 Github Auth Server에 AccessToken을 요청한다.
    
    7. Github Auth Server는 AccessToken을 발급해준다.
    
    8. 어플리케이션은 (7)에서 받은 AccessToken을 통해 Github Resource Server에 사용자의 정보를 요청한다.
    
    9. Github Resource Server는 사용자의 정보를 리턴해준다.
    
    10. 어플리케이션은 (9)에서 받은 유저 정보를 통해 로그인 절차를 처리한다.

- 위 과정에서 Filter는 `SocialLoginFilter` 를 사용하였으며,  로직을 처리하는 부분은 `SocialLoginAuthenticationProvider` 를 사용하였다.
- 또한 `SocialLoginFilter`와 `SocialLoginAuthenticationProvider` 사이의 통신은 `SocialPreAuthorizationToken`, `SocialPostAuthorizationToken` 을 이용하였다.

## 권한 정책

WoowaCrew의 권한은 4가지로 나눠져 있으며 다음과 같다.

    - PRECOURSE : 최초 회원가입을 한 유저 및 관리자에 의해 승인이 필요한 권한
    - CREW : 우아한테크코스 크루
    - COACH : 우아한테크코스 코치, 리뷰어
    - ADMIN : 우아크루 관리자

권한 정책은 `AbstractSecurityConfig` 에 등록되어 있으며 주요 내용은 다음과 같다.

```java
    	@Override
        public void configure(WebSecurity web) throws Exception {
            //정적 페이지는 무시한다.
            web.ignoring()
                    .mvcMatchers("/css/**", "/image/**", "/js/**", "/favicon.ico");
        }
    
        @Override
        protected void configure(HttpSecurity http) throws Exception {
            http
                    .csrf().disable()
                    .cors().disable();
            http
                    .authorizeRequests()
                    //기본 페이지, 로그인 페이지, 검색은 모든 사람들에게 권한을 허용한다.
                    .antMatchers("/", "/login", "/login/**", "/search", "/search/**").permitAll()
                    //TODO: 임시권한입니다. 추후 삭제 필요
                    .antMatchers("/role/**").permitAll()
                    //로그인 된 사용자는 접근거부 페이지, 개인정보 입력 페이지, 개인정보 업데이트 기능만을 사용할 수 있다.
                    .antMatchers("/accessdeny", "/users/form", "/users/update").authenticated()
                    //그 외의 기능은 크루 이상의 권한을 가진자만 사용할 수 있다.
                    .anyRequest().hasAnyRole(UserRole.ROLE_CREW.getRoleName(), UserRole.ROLE_COACH.getRoleName(), UserRole.ROLE_ADMIN.getRoleName())
                    .and()
                    .formLogin()
                    .loginPage("/login")
                    .and()
                    .exceptionHandling().accessDeniedHandler(new AccessDenyHandler())
                    .and()
                    .logout()
                    .logoutSuccessUrl("/");
            http
                    .addFilterBefore(socialLoginFilter(), UsernamePasswordAuthenticationFilter.class);
        }
```

## Test

테스트를 위해 테스트 가능한 부분과 그렇지 않은 부분을 분리하여 테스트를 진행했으며 그에 따른 설정 방법은 다음과 같다.

**테스트 불가능한 부분**

- 인수테스트
    - **oauth를 통해 인증을 받는 부분** : valid한 code를 생성할 수 없기 때문에 인수테스트를 진행하기 힘들다.
- 클래스
    - AccesToken
- 메소드
    - `GithubOauthService.getAccessToken()` : 사용자에게 받은 code를 통해 AccessToken객체를 반환해주는 메소드. 하지만 valid한 code 생성이 힘들기 때문에 테스트 불가
    - `GithubOauthService.getUserInfo()` : AccessToken을 통해 사용자 정보를 반환해주는 메소드. 하지만 AccessToken생성이 불가하기 때문에 테스트 불가

**해결방안**

- 위의 클래스와 메소드는 테스트 불가 상태로 진행.
- 하지만 oauth를 통한 인증은 다른 인수테스트를 위해서라도 필요한 기능이기 때문에 test모듈안에 별도의 클래스들을 생성하여 진행

해결을 위해 test 모듈안에 다음과 같은 클래스들을 생성.

- `SocialLoginTestFilter` : Production code의 `SocialLoginFilter`를 상속받아 `attemptAuthentication()` 를 오버라이딩

```java
    	@Override
        public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response) throws AuthenticationException, IOException, ServletException {
            //권한과 oauthId를 임의로 입력 받는다.
    				String role = request.getParameter("role");
            String oauthId = request.getParameter("oauthId");
    
            return super.getAuthenticationManager().authenticate(new SocialPreAuthorizationToken(role, oauthId));
        }
```

- `TestLoginProvider` : Production code의 `SocialLoginAuthenticationProvider` 를 상속받아 `authenticate()` 를 오버라이딩

```java
    		//SocialLoginTestFilter에서 입력받은 role과 oauthId를 통해 임의로 유저를 생성하여 저장한다.
    	@Override
        public Authentication authenticate(Authentication authentication) throws AuthenticationException {
            Degree degree = degreeRepository.findByNumber(Degree.NONE_DEGREE)
                    .orElseThrow(IllegalArgumentException::new);
            String oauthId = (String) authentication.getCredentials();
            String role = (String) authentication.getPrincipal();
    
            UserRole userRole = Arrays.stream(UserRole.values()).filter(value -> value.toString().equals(role))
                    .findFirst()
                    .orElseThrow(() -> new IllegalArgumentException("권한 못찾음"));
            User user = userRepository.findByOauthId(oauthId)
                    .orElseGet(() -> userRepository.save(new User(oauthId, userRole, degree)));
    
            UserContext userContext = new ModelMapper().map(user, UserContext.class);
            return new SocialPostAuthorizationToken(userContext, userContext, Arrays.asList(new SimpleGrantedAuthority(userRole.toString())));
        }
```

- `SecurityConfig` : Production code의 `SecurityConfig` 대신 위에서 정의한 `SocialLoginTestFilter`, `TestLoginProvider` 를 등록해준다.

```java
    @Configuration
    @EnableWebSecurity
    @EnableGlobalMethodSecurity(prePostEnabled = true)
    public class SecurityConfig extends AbstractSecurityConfig {
        private final TestLoginProvider testLoginProvider;
    
        public SecurityConfig(TestLoginProvider testLoginProvider) {
            this.testLoginProvider = testLoginProvider;
        }
    
        @Override
        protected SocialLoginFilter socialLoginFilter() throws Exception {
            SocialLoginTestFilter filter = new SocialLoginTestFilter("/oauth/github");
            filter.setAuthenticationManager(super.authenticationManagerBean());
    
            return filter;
        }
    
        @Override
        protected void configure(AuthenticationManagerBuilder auth) throws Exception {
            auth
                    .authenticationProvider(testLoginProvider);
        }
    }
```

- `CommonTestController`  : 4가지 권한에 맞춰 유저의 Cookie를 발급해주는 Controller

```java
    @SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
    public class CommonTestController {
        @Autowired
        private WebTestClient webTestClient;
    
        protected String loginWithPrecourse() {
            return loginWith("precousre", UserRole.ROLE_PRECOURSE.toString());
        }
    
        protected String loginWithCrew() {
            return loginWith("crew", UserRole.ROLE_CREW.toString());
        }
    
        protected String loginWithCoach() {
            return loginWith("coach", UserRole.ROLE_COACH.toString());
        }
    
        protected String loginWithAdmin() {
            return loginWith("admin", UserRole.ROLE_ADMIN.toString());
        }
    
        private String loginWith(String oauthId, String role) {
            final String[] cookie = new String[1];
    
            webTestClient.get()
                    .uri("/oauth/github?role=" + role + "&oauthId=" + oauthId)
                    .exchange()
                    .expectBody()
                    .consumeWith(response -> {
                        List<ResponseCookie> jsessionid = response.getResponseCookies().get("JSESSIONID");
                        cookie[0] = jsessionid.get(0).getName() + "=" + jsessionid.get(0).getValue();
    
                    });
    
            return cookie[0];
        }
    }
```

**사용예시**

`AdminControllerTest`

```java
    @SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
    //CommonTestController를 상속받는다
    class AdminControllerTest extends CommonTestController {
        @Autowired
        private WebTestClient webTestClient;
    
        @Test
        void admin이_아닐시_redirection발생() {
    				//CommonTestController에 Crew권한에 대한 Cookie 발급 요청
            String cookie = loginWithCrew();
    
            webTestClient.get()
                    .uri("/admin")
    								//요청 시 헤더에 다음과 같이 Cookie값을 셋팅 해준다.
                    .header("Cookie", cookie)
                    .exchange()
                    .expectStatus().is3xxRedirection()
                    .expectHeader()
                    .value("Location", Matchers.containsString("/accessdeny"));
        }
    
        @Test
        void admin이면_admin페이지가_보여진다() {
    				//CommonTestController에 Admin권한에 대한 Cookie 발급 요청
            String cookie = loginWithAdmin();
    
            webTestClient.get()
                    .uri("/admin")
    								//요청 시 헤더에 다음과 같이 Cookie값을 셋팅 해준다.
                    .header("Cookie", cookie)
                    .exchange()
                    .expectStatus().isOk()
                    .expectBody()
                    .consumeWith(response -> {
                        String body = new String(response.getResponseBody());
                        assertTrue(body.contains("관리자 페이지"));
                    });
        }
    }
```