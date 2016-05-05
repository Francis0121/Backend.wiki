### Unit Test
- For each class (controller, services, DAOs) separately with mocked all other classes
```java
@RunWith(MockitoJUnitRunner.class)
public class BoardControllerTest {
	private @Mock BoardService boardService;
	private @InjectMocks BoardController boardController;
}
```
With this declaration you are suppose to write a unit test. Unit tests are exercising a single class mocking all dependencies. Typically you will inject mocked dependencies declared like this in your test case:

### Integration Test
- For a whole single CRUD operation. For instance creating a user that exercises controller, service, DAO and in-memory database.
```java
@RunWith(SpringJUnit4ClassRunner.class)
```
Spring runner is meant for integration test. In this type of tests you are exercising a whole bunch of classes, in other words you are testing a single class with real dependencies (testing a controller with real services, DAOs, in-memory database, etc.)


