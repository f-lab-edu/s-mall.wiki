# Build.gradle 역할
## plugins
![image](https://user-images.githubusercontent.com/17060341/166413443-a66feafd-37cf-4847-82e0-04c1f8b0f2e7.png)
### org.springframework.boot
* 그래들에서 스프링 부트 지원
* 다른 플러그인이 적용되는 시점을 감지하고 자동으로 반응한다
  * 'java' 플러그인을 적용하면 jar을 빌드하는 태스크가 자동으로 구성된다.
* 스프링 부트 어플리케이션을 실행가능한 jar이나 war로 패키징해주는 기능을 가진다.
### io.spring.dependency-management
* 종속성을 추가할 경우 플러그인이 스프링 부트에 알맞는 라이브러리 버전을 자동으로 추가해준다.
* dependencies에 버전을 추가하지 않아도 자동으로 추가시켜준다.
### java
* 다음을 기반으로 Gradle Task가 수행된다.
  * 프로덕션 코드는 src/main/java 아래에 둔다.
  * 프로덕션 코드의 리소스들은 src/main/resources 아래에 둔다.
  * 테스트 코드는 src/test/java 아래에 둔다
  * 테스트 코드 리소스들은 src/test/resources 아래에 둔다.
* 다음 그래들 태스크가 추가된다.
  * compileJava
    * src/main/java 아래의 코드들을 컴파일
  * processResources
    * src/main/resources 아래의 파일들을 build/resources/main 아래에 옮김
  * classes
    * complieJava와 processResources를 같이 수행
  * complieTestJava
    * classes 수행 후 src/test/java 아래 코드들을 컴파일
  * processTestResources
    * src/test/resources 아래 파일들을 build/resources/test 아래에 옮김
  * testClasses
    * complieTestJava와 processTestResources를 같이 수행
  * jar
    * classes를 수행한 후 jar을 생성
  * javadoc
    * classes를 수행한 후 Javadoc를 이용하여 API 문서 생성
  * test
    * testClasses를 수행 후 테스트 수행
  * clean
    * build 디렉토리를 지운다.

## dependencies 옵션들
  * implementaion : 의존 라이브러리 수정 시 해당 라이브러리를 직접 참조하는 모듈들만 재 빌드
  * api(complie) : 의존 라이브러리 수정시 해당 라이브러리와 그 라이브러리에 의존하는 모듈들도 재 빌드 (공식문서에서 없어짐)
  * complieOnly : 컴파일 시에만 빌드하고 결과물에는 포함하지 않음
  * runtimeOnly : 런타임 때만 필요한 라이브러리
  * annotationProcessor : 어노테이션 프로세서 명시
  * testImplementation : 테스트 코드 수행시 적용

## implementation vs api
![image](https://user-images.githubusercontent.com/17060341/166415780-f3ca0da7-159b-4930-9137-297a67a5e2d4.png)
  * 종속성이 위 그림과 같은 관계에 있을 경우에 A가 변경될 경우
    * api(compile) : B와 C가 재빌드, 연결된 API 모두가 노출됨 (C에서 A접근 가능)
    * implementation : B까지만 재빌드, 연결된 API 모두 노출되지 않음 (C에서 A 접근 불가)
  * implementation이 빌드 범위가 줄어 빌드 시간이 빠르고 api는 모든 API 노출로 인해 보안상 문제가 발생할 수 있어 implementation을 사용이 권장된다.

# settings.gradle 역할
* setting.gragle : 프로젝트의 구성 정보를 기록하기 위해 필요
* 하위 프로젝트들의 관계를 정의한다.
* rootProject는 최상위 프로젝트이다.
* include ‘하위프로젝트명’ 으로 하위 프로젝트를 추가할 수 있다.
* 멀티 모듈에서 모듈간의 관계를 정의하기 위한 gradle로 단일 모듈에서의 사용은 선택이다.

