> 작성자: imissyoubrad@gmail.com

> 제목: Chapter 3. 소스 흐름도

> 이 문서는 예제 소스를 통해 간략적인 코딩 방법과 그 흐름의 이해를 돕기 위해 작성하였다.

> 또한, 권한을 가진 멤버라면 이 문서를 수정할 수 있다.


****

#### 1. 목표

* 등록된 회원 정보를 가져오는 소스를 작성한다. 

* MySQL 등과 같은 DB에 저장된 정보를 가져온다.

* 테스트 코드를 통해 회원 아이디를 입력받으면, 그 회원의 정보를 출력하는 소스를 작성한다.


#### 2. 소스

Chapter 2에서 봤듯이 Controller, Dao, Service 패키지의 소스를 추가하여야 한다. 사용자 정보를 입출력 받을 수 있는 Bean 패키지 및 클래스를 추가한다. 디렉터리 구조는 다음과 같다. src/main/java/com/narratage/reserve/user 아래에 패키지를 구성하겠다.  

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