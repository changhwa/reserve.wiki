> 작성자: imissyoubrad@gmail.com

> 제목: Chapter 4. 빈 와이어링

> 개요: 이번 챕터에서는 빈 선언, 생성자 주입과 세터 주입, 빈 와이어링에 대해 다룰 것이다.

> 또한, 권한을 가진 멤버라면 이 문서를 수정할 수 있다.


****

#### 1. 목표

* 

* 

* 


#### 2. 빈 와이어링

- 2.1 빈 선언

지금부터 프로그래밍 실력을 겨루는 대회를 열어 보자. 이 대회는 10분안에 몇 줄의 소스를 만들어 내는지가 관건이다. (물론 라인수가 프로그래밍 실력과 무관하다.) Performance 인터페이스를 정의하자.

[source 2.1]
<pre>
package com.imissyoubrad.programmercontest

public interface Performance {
	void perform() throws PerformanceException; 
}
</pre>


- 2.1.1 스프링 설정

스프링 3.0에서는 두 가지 방식으로 스프링 컨테이너에 빈을 설정할 수 있다. 전통적으로 스프링 설정은 하나 이상의 XML 파일에 정의된다. 하지만 스프링 3.0은 자바 기반의 설정 옵션을 제공한다. 지금은 전통적인 XML 옵션에 초점을 맞추겠다.

XML 에 빈을 설정할 경우 스프링 설정 파일의 루트 엘리먼트는 스프링의 beans 스키마에서 <beans> 엘리먼트다.

[source 2.2]
<pre>
test
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
		xmls:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xsi:schemaLocation="http://www.springframework.org/schema/beans
			http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
	<!--여기까지가 빈 선언-->
</beans>
test
</pre>

<beans> 안에 <bean> 선언을 포함해 스프링 설정을 모두 배치할 수 있다. 하지만 beans 네임스페이스가 접하게 될 유일한 네임스페이스는 아니다. 코어 스프링 프레임워크에는 다음과 같은 열 개의 네임스페이스가 있다.

- aop
  - AOP 선언을 위한 엘리먼트와 @AspectJ 애너테이션이 적용된 클래스를 자동으로 스프링 애스펙트로 프록시하는 엘리먼트를 제공한다.
- beans
  - 핵심 원시 스프링 네임스페이스로, 빈의 선언과 연결 방법을 정의할 수 있도록 한다.
- context
  - 스프링에 의해 직접 관리되지 않는 객체의 주입과 빈을 오토디텍트하고 오토와이어링하는 기능을 포함하여 스프링 애플리케이션 컨텍스트를 설정하기 위한 엘리먼트를 제공한다.
- jee
  - JNDI와 EJB 등의 Java EE API와의 통합을 제공한다.
- jms
  - 메시지 드리븐 POJO를 선언하기 위한 설정 엘리먼트를 제공한다.
- lang
  - Groovy, JRuby, BeanShell 스크립트로 구현되는 빈의 선언을 가능하게 한다.
- mvc
  - 애너테이션 지향 컨트롤러, 뷰 컨트롤러, 그리고 인터셉터 등의 스프링 MVc 기능을 가능하게 한다.
- oxm
  - 스프링의 객체 대 XML 매핑 구조의 설정을 지원한다.
- tx
  - 선언적 트랜젝션 설정을 제공한다.
- util
  - 유틸리티 엘리먼트의 다양한 선택. 컬렉션을 빈으로 선언하는 기능과 프로퍼티 대치(placeholder) 엘리먼트에 대한 지원을 포함한다.

스프링 프레임워크가 제공하는 네임스페이스는 이외에도 시큐리티, 스프링 웹 플로, 그리고 스프링 DM 등의 다양한 스프링 포트폴리오 멤버 역시 자체적인 스프링 설정 네임스페이스를 제공한다.


- 2.1.2 간단한 빈 선언

SmartProgrammer 는 10줄의 소스를 짤 수 있다고 가정하였을 때, 인터페이스를 구현해 보자. 또한 생성자를 통해 다른 숫자를 부여할 수 있다.

[source 2.3]
<pre>
package com.imissyoubrad.programmercontest

public class SmartProgrammer implements Performance {
	private int coding = 10;

	public SmartProgrammer() {

	}

	public SmartProgrammer(int coding) {
		this.coding = coding;
	}

	public void perform() thrws PerformanceException {
		System.out.println("Line of source code: " + this.coding);
	}
}
</pre>

다음은 NerdProgrammer 의 차례다. NerdProgrammer 는 스프링 설정 파일(spring-conf.xml)에 다음과 같이 선언되어 있다.

\<bean id="NerdProgrammer" class="com.imissyoubrad.programmercontest.SmartProgrammer" />


<bean> 엘리먼트는 스프링에서 가장 기본적인 설정 단위로, 스프링에게 객체를 만들어 달라는 의미다. 간단하게 선언한 <bean> 을 이용하여 NerdProgrammer 를 스프링에서 관리되는 (Spring-managed) 빈으로 선언했다.
id 애트리뷰트는 해당 빈을 스프링 컨테이너에서 참조할 때 사용하는 이름을 나타낸다. 즉, 이 빈은 이제 NerdProgrammer 라는 이름을 갖는다. 또한 class 애트리뷰트는 스프링에게 빈의 타입을 말해 준다.

NerdProgrammer 를 로드하려면 다음과 같이 스프링 애플리케이션 컨텍스트를 설정하면 된다.

[source 2.4]
<pre>
ApplicationContext ctx = new ClassPathXmlApplicationContext(
	"com/imissyoubrad/programmercontest/spring-conf.xml");

Performance programmer = (Performance) ctx.getBean("NerdProgrammer");
programmer.perform();
</pre>

이 코드가 실행된다면 다음과 같이 출력될 것이다. (실제로 안될 것이다. 테스트 해보지 않았다.)
- Line of source code: 10 

하지만 NerdProgrammer 는 50줄을 코딩할 수 있다. 만약 NerdProgrammer 가 우승하고 싶다면 훨씬 많은 라인을 코딩해야 한다.


****

- bean
  - UserBean.java
- controller
  - UserController.java
- dao
  - UserDao.java
  - UserDaoImpl.java
- service
  - UserService.java
  - UserServiceImpl.java


UserBean.java 소스는 다음과 같다. user_id, password, name은 회원가입 시 필수로 입력되야 하는 값이다. 각각의 변수에 getter, setter를 추가한 모습이다.
<pre>
public class UserBean {
	
	private String user_id;
	private String password;
	private String name;
	
	public String getUser_id() {
		return user_id;
	}
	public void setUser_id(String user_id) {
		this.user_id = user_id;
	}
	public String getPassword() {
		return password;
	}
	public void setPassword(String password) {
		this.password = password;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
}
</pre>

참고로 sql 쿼리는 다음과 같다. id는 sequence하게 증가하도록 하였다.
<pre>
CREATE TABLE `member` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` varchar(50) NOT NULL,
  `password` varchar(32) NOT NULL,
  `name` varchar(50) NOT NULL
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
</pre>

Service 패키지를 살펴보자. Service는 팀원이 사용할 수도 있는 패키지라서 Interface를 잘 정의해야한다. 먼저 Interface를 정의하자. UserService Interface의 내용은 다음과 같다.

- boolean duplicateUser(String user_id): user_id 값을 받아서 등록된 사용자가 있는지 검출하기 위한 클래스이다. 보면 boolean형으로 반환하는데 MySQL의 count() 함수를 사용하여 동일한 user_id 값이 0이 아닐 경우 false를 반환한다.
- UserBean getUserInfo(String user_id): DB에 저장된 레코드 중 user_id와 동일한 값일 때, 사용자의 모든 정보가 들어있는 UserBean 클래스를 반환한다.
- boolean deleteUser(String user_id, String password): user_id와 password를 입력받아 저장된 사용자를 삭제하는 메소드다. 반환형으로 정상적으로 삭제되었으면 true, 그렇지 않을 경우 false 값을 반환한다. 

UserService.java 소스는 다음과 같다.
<pre>
public interface UserService {
	public boolean duplicateUser(String user_id);
	public UserBean getUserInfo(String user_id);
	public boolean deleteUser(String user_id, String password);
}
</pre>

Interface를 구현해 보자. UserServiceImpl.java는 다음과 같다. 아마 다음 소스를 그대로 베끼게 된다면 실행 안될 가능성도 있을 것이다. 그러니 대략적인 코딩 흐름만 파악하도록 하자.
<pre>
@Service("userService")
public class UserServiceImpl implements UserService{
	
	@Autowired
	private UserDao userDao;

	public boolean duplicateUser(String user_id) {
		int flag = userDao.duplicateUser(user_id);
		if(flag == 0){
			return true;
		}
		else{
			return false;
		}
	}

	public UserBean getUserInfo(String user_id) {
		return userDao.getUserInfo(user_id);
	}

	public int deleteUser(String user_id, String password) {
		// TODO Auto-generated method stub
		return 0;
	}
}
</pre>