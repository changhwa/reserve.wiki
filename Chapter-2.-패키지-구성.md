> 작성자: imissyoubrad@gmail.com

> 제목: Chapter 2. 패키지 구성

> 이 문서는 Spring Air 프로젝트에서 패키지의 역할과 어떤식으로 구현해야 하는지에 대한 설명 문서다.

> 또한, 권한을 가진 멤버라면 이 문서를 수정할 수 있다.


****

#### 1. 패키지 구성

* 기본적으로 패키지는 Controller, Service, Dao, Bean으로 구성된다. 그 외 각자의 사용에 맞게 패키지를 추가할 수 있다.  


#### 2. 패키지들의 역할

* Controller: web으로부터 이벤트를 받아 Service에 넘겨주는 역할

* Service: Controller로 부터 데이터를 받아 Dao를 호출하고 리턴받는 역할

* Dao: Service로 부터 처리된 데이터를 받아 mybatis등을 이용하여 DB 처리 후 리턴 역할


#### 3. 파일 명명

* Controller: XxxxService, XxxxServiceImpl

* Service: XxxxController

* Dao: XxxxDao, XxxxDaoImpl

* Util: XxxxUtil


#### 4. 규칙

* Util 클래스 작성 시 issue에 명시할 것

* Bean 클래스 작성 시 컬럼명과 일치시킬 것

* 데이터 가공은 최대한 Service 패키지에서 구현. 단, 필요 시 Controller에서 구현 가능

* 메소드 구현 시 그 이름만으로 기능이 짐작이 가능하도록 작성할 것


