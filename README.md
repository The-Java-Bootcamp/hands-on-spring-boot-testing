# Hands-On Spring Boot Testing

Learn Spring Boot testing in 13 hands-on labs: JUnit 5, Mockito, MockMvc, Testcontainers with PostgreSQL, REST Assured and JaCoCo.

**Start here: [Hands-On Spring Boot Testing on Java Pro Academy](https://javapro.academy/labs/hands-on-spring-boot-testing/)**

Learn to test a Spring Boot application by finding real bugs in a real REST API with tests you write yourself. 13 hands-on labs cover JUnit, parameterized tests, test-driven development, Mockito, @WebMvcTest and MockMvc, @DataJpaTest on PostgreSQL with Testcontainers, @SpringBootTest, REST Assured and JaCoCo, on a real development machine with Java 21, Spring Boot 4 and Docker. Part of Live Range: 130+ hands-on labs across Spring Boot, Spring Security, testing, React, Maven, Docker and Kubernetes, growing to nearly 300, all for one subscription.

## How the labs work

- **Real environment:** Real Dev Machine with VSCodium, in your browser. Nothing to install.
- **Scenario-based:** every lab is a situation from work, not a list of commands to copy.
- **Check My Lab:** checks the real state of the machine and tells you what you got right and what is still missing.

## Modules

| # | Module | Labs |
|---|---|---|
| 1 | [JUnit Foundations](https://javapro.academy/labs/hands-on-spring-boot-testing/) | 3 |
| 2 | [Test-Driven Development](https://javapro.academy/labs/hands-on-spring-boot-testing/) | 1 |
| 3 | [Mocking with Mockito](https://javapro.academy/labs/hands-on-spring-boot-testing/) | 2 |
| 4 | [Checkpoint A](https://javapro.academy/labs/hands-on-spring-boot-testing/) | 1 |
| 5 | [Testing Spring Boot Layers](https://javapro.academy/labs/hands-on-spring-boot-testing/) | 2 |
| 6 | [Integration Testing](https://javapro.academy/labs/hands-on-spring-boot-testing/) | 2 |
| 7 | [Checkpoint B](https://javapro.academy/labs/hands-on-spring-boot-testing/) | 1 |
| 8 | [Test Quality](https://javapro.academy/labs/hands-on-spring-boot-testing/) | 1 |

## All 13 labs

### 1. JUnit Foundations

Write unit tests for plain Java classes with JUnit: assertions and readable failure messages, fixtures with @BeforeEach, @Nested groups, and parameterized tests.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 1.1 [Writing Your First JUnit Tests](https://javapro.academy/labs/hands-on-spring-boot-testing/junit-foundations/writing-your-first-junit-tests/) | Writing and running JUnit tests from the terminal with Maven, reading a failing test's output, using assertEquals, assertThrows and assertAll, and writing failure messages that explain the failure. | Beginner | 35m |
| 1.2 [Structuring Tests with Lifecycle Methods and @Nested](https://javapro.academy/labs/hands-on-spring-boot-testing/junit-foundations/structuring-tests-with-lifecycle-methods-and-nested/) | Building test fixtures with @BeforeEach, finding and removing order dependence between tests, organising tests with @Nested and @DisplayName, and running one class, one method or one nested class with -Dtest. | Beginner | 35m |
| 1.3 [Parameterized Tests](https://javapro.academy/labs/hands-on-spring-boot-testing/junit-foundations/parameterized-tests/) | Writing parameterized tests with @ParameterizedTest, supplying arguments with @CsvSource, @ValueSource and @EnumSource, naming each case, and choosing between one parameterized test and several separate ones. | Beginner | 35m |

### 2. Test-Driven Development

Build a feature test-first with the red, green, refactor cycle, and turn a bug report into a failing test before fixing it.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 2.1 [Test-Driven Development](https://javapro.academy/labs/hands-on-spring-boot-testing/test-driven-development/test-driven-development/) | Building a feature test-first with the red, green, refactor cycle, letting each failing test decide the next piece of code, refactoring with a passing suite, and reproducing a bug report as a failing test before fixing it. | Beginner | 40m |

### 3. Mocking with Mockito

Unit test Spring services with Mockito: mocks, stubs, verification and ArgumentCaptor, and learn to spot and rewrite a test that only tests its own mocks.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 3.1 [Mocks, Stubs and Verification with Mockito](https://javapro.academy/labs/hands-on-spring-boot-testing/mocking-with-mockito/mocks-stubs-and-verification-with-mockito/) | Replacing a service's collaborators with Mockito mocks using @Mock and MockitoExtension, stubbing with when and thenReturn, verifying interactions with verify, times and never, and inspecting arguments with ArgumentCaptor. | Intermediate | 40m |
| 3.2 [Spies, Real Collaborators and Over-Mocking](https://javapro.academy/labs/hands-on-spring-boot-testing/mocking-with-mockito/spies-real-collaborators-and-over-mocking/) | Recognising a test that tests its own mocks, choosing between a mock, a spy and a real object, rewriting an over-mocked test to mock only the boundary, and writing stubs and checks with BDDMockito's given and then. | Intermediate | 35m |

### 4. Checkpoint A

Write the tests of a service on your own from a written list of its rules, with mocked repositories and real domain objects.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 4.1 [Challenge: Testing a Service from a Spec](https://javapro.academy/labs/hands-on-spring-boot-testing/checkpoint-a/challenge-testing-a-service-from-a-spec/) | Planning and writing the tests of a Spring service from a list of its rules, with mocked repositories and real domain objects, covering what a method returns, what it changes and its failure cases. | Intermediate | 45m |

### 5. Testing Spring Boot Layers

Test a Spring Boot application one layer at a time: controllers with @WebMvcTest and MockMvc, and repositories with @DataJpaTest on a real PostgreSQL started by Testcontainers.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 5.1 [Controller Tests with @WebMvcTest and MockMvc](https://javapro.academy/labs/hands-on-spring-boot-testing/testing-spring-boot-layers/controller-tests-with-webmvctest-and-mockmvc/) | Writing controller slice tests with @WebMvcTest and @MockitoBean, sending requests and checking status, headers and JSON with MockMvc and jsonPath, and testing request validation and error responses. | Intermediate | 40m |
| 5.2 [Repository Tests with @DataJpaTest and Testcontainers](https://javapro.academy/labs/hands-on-spring-boot-testing/testing-spring-boot-layers/repository-tests-with-datajpatest-and-testcontainers/) | Testing a Spring Data JPA repository with @DataJpaTest and TestEntityManager, running the same tests on a real PostgreSQL with Testcontainers and @ServiceConnection, and finding behaviour that differs from an in-memory database. | Intermediate | 40m |

### 6. Integration Testing

Start the whole application with @SpringBootTest on a random port and PostgreSQL in a container, and test the REST API over HTTP with REST Assured.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 6.1 [Full Application Tests with @SpringBootTest](https://javapro.academy/labs/hands-on-spring-boot-testing/integration-testing/full-application-tests-with-springboottest/) | Starting the whole application on a random port with @SpringBootTest, calling it over HTTP from a test, keeping tests independent when they share a database, and sharing one container and one application context across test classes. | Advanced | 40m |
| 6.2 [API Tests with REST Assured](https://javapro.academy/labs/hands-on-spring-boot-testing/integration-testing/api-tests-with-rest-assured/) | Writing REST API tests in REST Assured's given, when, then style, checking status, headers, JSON paths and error bodies, chaining requests by extracting values from responses, and deciding what belongs in an API test. | Advanced | 40m |

### 7. Checkpoint B

Test one feature at every level on your own from a written spec: a controller slice, repository tests on PostgreSQL and a full application test.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 7.1 [Challenge: Testing a Feature at Every Level](https://javapro.academy/labs/hands-on-spring-boot-testing/checkpoint-b/challenge-testing-a-feature-at-every-level/) | Testing one feature at every level from a written spec: a @WebMvcTest slice for the controller, repository tests on PostgreSQL, and one full application test for the whole path. | Advanced | 45m |

### 8. Test Quality

Read a JaCoCo code coverage report for the gaps that matter, and fix flaky tests caused by shared state and by the real clock.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 8.1 [Code Coverage with JaCoCo and Fixing Flaky Tests](https://javapro.academy/labs/hands-on-spring-boot-testing/test-quality/code-coverage-with-jacoco-and-fixing-flaky-tests/) | Generating and reading a JaCoCo code coverage report, finding the coverage gap that matters, fixing a flaky test caused by state shared between test classes, and making time-dependent code testable with an injected Clock. | Advanced | 40m |

## About

These labs are built by [Java Pro Academy](https://javapro.academy/). Browse every course at [javapro.academy/labs](https://javapro.academy/labs/) and the certification prep at [javapro.academy/certifications](https://javapro.academy/certifications/).
