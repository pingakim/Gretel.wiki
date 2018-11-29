# 1. 참고사이트
* Springboot - https://spring.io/guides
* Git 튜토리얼 이지 - https://www.katacoda.com/courses/git
* Git commit 가지고 놀기 - http://learngitbranching.js.org/
* Git 백과 - https://www.atlassian.com/git/tutorials
* markdown - https://github.com/wookeeda/document/blob/master/MarkDown_%EC%A0%95%EB%A6%AC.md
* AWS MySQL 생성하기 - https://aws.amazon.com/ko/getting-started/tutorials/create-mysql-db/

# 2. 개발 Setting
1. Create New Project > Spring Initializr > project SDK 선택 후 Next  
2. Group : com.hanzel / Artifact : gretel / Type : Gradle Project / Java version : 11 입력 후 Next  
3. Web - Web / SQL - MySQL, MyBatis 선택 후 Next  
4. application.properties에 아래 내용 추가 (url은 개인AWS 주소로 변경하기)
```properties
spring.jpa.hibernate.ddl-auto=create
spring.datasource.url=jdbc:mysql://rds-mysql-10mintutorial.cq29kb8b6fja.ap-northeast-2.rds.amazonaws.com:3306/db_example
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