## Getting started
There are some pitfalls and nuances in writing test for Hybris. For example, you should not use [`@Test(expected)`](https://wiki.hybris.com/display/release4/Testing+in+the+hybris+Multichannel+Suite#TestinginthehybrisMultichannelSuite-TestingExceptions) etc. Thus in order not to spend a lot of time searching for the causes of strange errors, it would be better to read the article [Testing in the hybris Multichannel Suite](https://wiki.hybris.com/display/release4/Testing+in+the+hybris+Multichannel+Suite). Please find some quotations from that article below.


## Available libraries for writing tests
Hybris Commerce Suite 5.5.1 contains the following libraries useful for writing tests:
* `junit-4.12.jar`
* `mockito-core-1.9.5.jar`
* `spring-test-4.1.4.RELEASE.jar`
* `easymock-3.1.jar`


## Types of hybris tests
There are several types of tests (see all types [here](https://wiki.hybris.com/display/release4/Testing+in+the+hybris+Multichannel+Suite#TestinginthehybrisMultichannelSuite-Annotations)):  
* Annotated by the `@UnitTest` — tests that _do not_ require a hybris environment (including the `JUnit tenant`) in which to run, and are therefore fast. Unless your test needs the hybris environment, for example because of the persistence layer, then you should consider writing a unit test instead with mocked-out dependencies.
* Annotated by the `@IntegrationTest` — tests that are to be executed _inside an application server environment_, like Apache Tomcat. This kind of tests requires the `JUnit tenant` activated.

So if you write simple unit test (without DB or hybris environment usage) — just annotate your test class with the `@UnitTest` annotation. Also you can extend our auxiliary class `com.epam.customer.BaseTest` (initializes mocks, defines `ExpectedException` `@Rule`). You don't need the `JUnit tenant`.

If you write integration test, then:
* Add MySQL driver to the classpath of the extension where your test class is located.
* Annotate your test class with the `@UnitTest` annotation and follow the [instruction](https://wiki.hybris.com/display/release4/Testing+in+the+hybris+Multichannel+Suite#TestinginthehybrisMultichannelSuite-ExecutingTests) (includes the steps of the `JUnit tenant` initialization).
* Consider to extend the `ServiceLayerTransactionalTest.class` (see details [here](https://wiki.hybris.com/display/release4/Testing+in+the+hybris+Multichannel+Suite#TestinginthehybrisMultichannelSuite-PreferredMechanism)).


## Executing Tests
You can run unit tests by means of IDE.
Also you can use the following Ant targets (see all targets and modifiers [here](https://wiki.hybris.com/display/release4/Testing+in+the+hybris+Multichannel+Suite#TestinginthehybrisMultichannelSuite-AntTargets)):
* `ant alltests`
* `ant unittests`
* `ant integrationtests`


## Errors
If you have errors, please check this [paragraph](https://wiki.hybris.com/display/release4/Testing+in+the+hybris+Multichannel+Suite#TestinginthehybrisMultichannelSuite-Eclipse).