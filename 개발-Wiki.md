# 1. 참고사이트
* Springboot - https://spring.io/guides
* Vue.js 설치하기 - https://kr.vuejs.org/v2/guide/installation.html
* Git 튜토리얼 이지 - https://www.katacoda.com/courses/git
* Git commit 가지고 놀기 - http://learngitbranching.js.org/
* Git 백과 - https://www.atlassian.com/git/tutorials
* markdown - https://github.com/wookeeda/document/blob/master/MarkDown_%EC%A0%95%EB%A6%AC.md
* AWS MySQL 생성하기 - https://aws.amazon.com/ko/getting-started/tutorials/create-mysql-db/
* Spring + Vue.js + Mybatis 연동하기 - https://kimyhcj.tistory.com/m/233?category=537761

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
5. Node.js 설치
6. 프로젝트 폴더 위치로 이동해 cmd에서 npm install vue-cli -g 입력해서 vue-cli 설치
7. 같은 위치에서 vue init webpack frontend 입력해서 프로젝트 생성
8. frontend > config > index.js 파일 중 build : {...} 부분의 index와 assetsRoot을 다음과 같이 수정
```
index : ... __dirname, '../../src/main/resources/static/index.html')
assetsRoot : ... __dirname, '../../src/main/resources/static')
```
9. npm run dev 실행하면 frontend 에 있는 파일을 webpack이 .vue 파일로 만들어줌(?)
10. File > Settings > Plugins 에서 Vue.js 검색 후 install 하면 .vue 파일도 syntax highlight 적용됨
11. Terminal에서 npm run build 후 npm start 하면 됨

# 3. AWS 관련
1. AWS RDS 왜 장소 바꿔서 다시 접근하면 안 될까? (MySQL Workbench 10006 에러 발생)  
 -> 접근하는 IP가 바뀌었기 때문  
 -> 로컬 PC에서 DB에 접근할 수 있도록 AWS에서 인바운드를 추가해주자  
```
1) RDS 대시보드 > 인스턴스 > 보안그룹 클릭  
2) 인바운드 탭 클릭  
3) 편집 버튼 클릭  
4) 규칙 추가  
5) 유형 : MYSQL/Aurora  
   (프로토콜 : TCP, 포트 범위 : 3306)  
   소스 : 직접 IP 입력 또는 내 IP 선택  
6) 저장  
```