# acceptanceTest 분리

현재 기존의 java gradle 프로젝트에서 인수테스트 폴더 `acceptance-test`를 분리했다.
```
    .
    ├── build
    │   ├── classes
    │   ├── libs
    │   ├── reports
    │   ├── resources
    │   ├── test-results
    │   └── tmp
    ├── gradle
    │   └── wrapper
    └── src
        ├── acceptance-test
        ├── main
        └── test
```
위와 같이 보면 src 아래에 gradle java 프로젝트 기본 구조에 `acceptance-test`폴더가 추가된 것을 볼 수 있다.

그냥 아무설정없이는 새롭게 추가한 `acceptance-test`는 아무 역할을 하지 못한다. 이를 위해 build.gradle에 몇가지 설정을 해주어야한다.

1. sourceSets

    `acceptance-test`를 테스트 폴더로 실행할 수 있도록 만들기 위한 핵심이다. 

        sourceSets {
            acceptanceTest {
                compileClasspath += main.output + test.output + configurations.testRuntime
                runtimeClasspath += output + compileClasspath
                java.srcDir file("src/acceptance-test/java")
            }
        }

    acceptanceTest 소스셋에 compileClasspath와 runtimeClasspath를 설정해주어야한다. 각각 main의 결과 파일을 가지므로 `+=` 로 추가한다.

    `java.srcDir file("${acceptanceDir}/java")`또한 중요한 부분이다. 현재 인수테스트는 `acceptance-test`라는 폴더명을 가지는데 해당 폴더에 해당하는 소스 셋임을 알려주는 방법이다. 이를 통해 Intellij가 인식하여 test를 구동할 수 있도록 도와준다.

    sourceSets을 추가하면 해당 소스셋 이름에 맞게 implementation, compileOnly, runtimeOnly task가 자동 생성된다. 즉, acceptanceTestImplementation, acceptanceTestCompileOnly, acceptanceTestRuntimeOnly가 자동으로 생성된다는 의미이다.

2. configurations

        configurations {
            acceptanceTestImplementation.extendsFrom testImplementation
            acceptanceTestRuntimeOnly.extendsFrom runtimeOnly
        }

    acceptanceTest 소스셋이 동작할 때 acceptanceTestImplementation, acceptanceTestCompileOnly, acceptanceTestRuntimeOnly가 동작한다. 이때 단위테스트를 할 때 사용하는 testImplementaion의 의존 설정을 반영하기 위해 `extendsFrom`을 사용한다.

3. task

    위 설정 2개만으로는 각자 테스트가 불가능하다 이를 위해서는 해당 소스셋을 대상으로하는 task를 정의해야한다.

        task acceptanceTest(type: Test) {
            description = 'run acceptance test'
            testClassesDirs = sourceSets.acceptanceTest.output.classesDirs
            classpath = sourceSets.acceptanceTest.runtimeClasspath
        
            dependsOn test
        }
        
        check {
            dependsOn acceptanceTest
        }

    acceptanceTest를 하기 위해 acceptanceTest 소스셋에 정의된 내용을 반영해주어야한다.

    - testClassesDirs: 테스트 코드 파일이 있는 곳을 설정
    - classpath: 해당 테스트 코드가 의존하는 jar 등이 있는 classpath를 설정

이 설정들을 `build.gradle`에 적용함으로써 인수테스트 폴더를 분리할 수 있다.