# 1. 참고사이트
* Springboot - https://spring.io/guides
* Vue.js 설치하기 - https://kr.vuejs.org/v2/guide/installation.html
* Git 튜토리얼 이지 - https://www.katacoda.com/courses/git
* Git commit 가지고 놀기 - http://learngitbranching.js.org/
* Git 백과 - https://www.atlassian.com/git/tutorials
* markdown - https://github.com/wookeeda/document/blob/master/MarkDown_%EC%A0%95%EB%A6%AC.md
* AWS MySQL 생성하기 - https://aws.amazon.com/ko/getting-started/tutorials/create-mysql-db/

# 2. 개발 Setting
1. Create New Project > Spring Initializr > project SDK 선택 후 Next  
2. Group : com.hansel / Artifact : gretel / Type : Gradle Project / Java version : 11 입력 후 Next  
3. Web - Web / SQL - MySQL, MyBatis 선택 후 Next  
4. application.properties에 아래 내용 추가 (url은 개인AWS 주소로 변경하기)
```properties
spring.jpa.hibernate.ddl-auto=create
spring.datasource.url=jdbc:mysql://db_url
spring.datasource.username=springuser
spring.datasource.password=ThePassword
```
5. MainController.java 생성 및 아래 내용 입력
```java
package com.hansel.gretel.main;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MainController {
    @RequestMapping("/")
    public String index() {
        return "Hello World!";
    }
}
```

# 3. IT 용어집
## npm / yarn
참고사이트 - https://www.sitepoint.com/yarn-vs-npm/  
npm(node package manager)은 자바스크립트 패키지 매니저이다.  
Node.js에서 사용할 수 있는 모듈들을 패키지화하여 모아둔 저장소 역할과 패키지 설치 및 관리를 위한 CLI(Command line interface)를 제공한다. 자신이 작성한 패키지를 공개할 수도 있고 필요한 패키지를 검색하여 재사용할 수도 있다.  
java의 JPM과 비슷  
  
yarn은 facebook에서 만든 새로운 자바스크립트 패키지 매니저  
궁극적으로 자바스크립트 패키지 관리자라는 의미에서 npm과 같음  
기존 npm의 단점을 해결하기 위해 개발  
yarn이 npm보다 빠르고 안정적이며 보안성이 뛰어나다고 함  
  
```
$ yarn global add vue-cli
$ vue init <template-name> <project-name>
```
이렇게 하면 vue.js 프로젝트 생성됨  
  
vue-cli 를 통해 큰 어려움없이 개발환경을 세팅할 수 있고, 실행까지 할 수 있게 됐습니다. 여기에는 또 멋진 기능이 있는데, 소스코드를 수정하면 자동으로 화면이 갱신됩니다. 단순히 갱신이 아니라 HMR(핫 모듈 리로딩)을 지원하기 때문에, 데이터의 변화없이 화면단이 교체됩니다.

## docker
참고사이트 - https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html  
튜토리얼 - https://blog.nacyot.com/articles/2014-01-27-easy-deploy-with-docker/  
컨테이너 기반의 오픈소스 가상화 플랫폼  
서버에서 이야기하는 컨테이너도 이와 비슷한데 다양한 프로그램, 실행환경을 컨테이너로 추상화하고 동일한 인터페이스를 제공하여 프로그램의 배포 및 관리를 단순하게 해줍니다.  
백엔드 프로그램, 데이터베이스 서버, 메시지 큐등 어떤 프로그램도 컨테이너로 추상화할 수 있고 조립PC, AWS, Azure, Google cloud등 어디에서든 실행할 수 있습니다.