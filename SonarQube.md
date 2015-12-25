**SonarQube** is well-known continuous code inspection tool for increasing code quality (https://en.wikipedia.org/wiki/SonarQube).

There are several steps to adjust SonarQube:

1. Download SonarQube [here](http://www.sonarqube.org/downloads/) (version 4.5.6 is preferable as LTS (long-timre support) version) and unpack to arbitrary folder, `SONAR_QUBE_HOME` in next steps.
2. Download Java-plugin for SonarQube [here](http://docs.sonarqube.org/display/PLUG/Java+Plugin) in order to analyse Java-based project. By default this plugin consists [JaCoCo](https://en.wikipedia.org/wiki/Java_Code_Coverage_Tools#JaCoCo) code coverage tool - but you are free to use another, like Cobertura, etc. Put this plugin into `SONAR_QUBE_HOME\extensions\plugins`.
3. Download SonarQube Scanner [here](http://docs.sonarqube.org/display/SONAR/Installing+and+Configuring+SonarQube+Scanner) and unpack to arbitrary folder, `SONAR_RUNNER_HOME` in next steps.
4. In `SONAR_QUBE_HOME\conf\wrapper.conf` edit the only `wrapper.java.command=JAVA_HOME\bin\java`, without .exe extension, **it's important**. After that you can start empty SonarQube with, depends on host's OS, `SONAR_QUBE_HOME\bin\windows-x86-64\StartSonar.bat`, for example.
5. Specify environment variable `SONAR_RUNNER_HOME`, so that you can start scanner from any place in your system, especially from the root of your project, `PROJECT_ROOT` in next steps.
6. In `PROJECT_ROOT` create `sonar-project.properties` file with such kind of content:
`sonar.projectKey=prototype`
`sonar.projectName=prototype`
`sonar.projectVersion=1.0`
`sonar.sources=epamcore\\src,epamcore\\web,epamcscockpit\\src,epamcscockpit\\web,epamcustomer\\src,epamcustomer\\web,epamorder\\src,epamorder\\web,epamticket\\src,epamticket\\web`
`sonar.tests=epamcore\\testsrc,epamcscockpit\\testsrc,epamcustomer\\testsrc,epamorder\\testsrc,epamticket\\testsrc`
`sonar.java.binaries=epamcore\\classes,epamcscockpit\\classes,epamcustomer\\classes,epamorder\\classes,epamticket\\classes`
`sonar.language=java`
`sonar.sourceEncoding=UTF-8`
`sonar.junit.reportsPath=junit-report`
`sonar.jacoco.reportPath=jacoco.exec`
7. From `PROJECT_ROOT` you can start scanner with `sonar_runner` command manually, by cron, as Jenkins task, etc. By default SonarQube is available on `http://localhost:9000`, so that after scan you can see metrics of project by this link.
8. For test coverage metric you should use [JaCoCo Ant tasks](http://eclemma.org/jacoco/trunk/doc/ant.html#coverage). 

**TODO**: investigate JaCoCo proper using with Hybris platform in order to complex structure of the last.

Useful links:
http://www.sonarqube.org/measure-coverage-by-integration-tests-with-sonar-updated/

