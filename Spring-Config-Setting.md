### Set Properties. And Use @Value Annotation

[1] Add `@PropertySource` Annotation at RootApplicationConfig.class
```java
@Configuration
@PropertySource(value = "classpath:properties/default.properties")
public class RootApplicationConfig {
}
```

[2] Add `default.properties` file at `resources` directory 

[3] If you user `@Value` Annotation. Add below code in RootApplicationConfig.class
```java
@Bean
public PropertySourcesPlaceholderConfigurer propertySourcesPlaceholderConfigurer() {
	return new PropertySourcesPlaceholderConfigurer();
}
```

### Set @Transactional

[1] Add `PlatformTransactionManager` Implement class. So I add `DataSourceTransactionManager` class bean create.
```java
@Bean
public DataSourceTransactionManager dataSourceTransactionManager() {
	return new DataSourceTransactionManager(dataSource);
}
```

[2] Add **@EnableTransactionManagement** Annotation at java config class. ( If you use xml, you add 'tx:anntoation-driven') [[Link] Docs](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/transaction/annotation/EnableTransactionManagement.html)
```java
@Configuration
@EnableTransactionManagement()
public class JdbcTemplateConfig {
	...
}
```

[3] Add **@Transactional** Annotation. Now I implement only repository so I add this repoistory Class.
```java
@Repository
public class BoardRepositoryImpl implements BoardRepository {
	...
	@Override
	@Transactional(readOnly = true, propagation = Propagation.REQUIRED, isolation = Isolation.SERIALIZABLE)
	public Board insert(Board board) {
		...
	}
}
```

[[Link] Spring Transactional(kor)](http://egloos.zum.com/springmvc/v/499291)

##### Propagation [[Link] Docs](http://docs.spring.io/autorepo/docs/spring-framework/3.2.16.RELEASE/javadoc-api/org/springframework/transaction/annotation/Propagation.html)
- REQUIRED
- REQUIRES_NEW
- SUPPORTS
- NOT_SUPPORTED
- NESTED
- NEVER
- MANDATORY

##### Isolation [[Link] Docs](http://docs.spring.io/autorepo/docs/spring-framework/3.2.16.RELEASE/javadoc-api/org/springframework/transaction/annotation/Isolation.html)
- READ_COMMITED
- READ_UNCOMMITED
- REPEATABLE_READ
- SERIALIZABLE