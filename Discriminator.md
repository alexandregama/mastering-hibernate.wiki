```java
@Table(name = "users")
@Entity
@DiscriminatorValue(value = "USER")
@DiscriminatorColumn(name = "user_type")
public class User {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	@Column(name = "name")
	private String name;
	
	@Deprecated //Hibernate eyes only
	User() {
	}
	
	public User(String name) {
		this.name = name;
	}

	public Long getId() {
		return id;
	}

	public void setId(Long id) {
		this.id = id;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}
}
```

```java
@Entity
@DiscriminatorValue(value = "GUEST")
public class Guest extends User {

	@Column(name = "nickname")
	private String nickname;
	
	@Deprecated //Hibernate eyes only
	Guest() {
	}

	public String getNickname() {
		return nickname;
	}

	public void setNickname(String nickname) {
		this.nickname = nickname;
	}
}
```

```java
@Entity
@DiscriminatorValue(value = "HOST")
public class Host extends User {

	@Column(name = "address")
	private String address;
	
	@Deprecated //Hibernate eyes only
	Host() {
	}

	public String getAddress() {
		return address;
	}

	public void setAddress(String address) {
		this.address = address;
	}
	
}

```