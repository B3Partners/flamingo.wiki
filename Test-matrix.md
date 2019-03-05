## what tests are there
For each module in the code there is a `...\src\test\java` directory that holds the tests.


## test coverage
Test coverage is measured using [CodeCov](https://codecov.io/gh/flamingo-geocms/flamingo), you can see some pretty pictures there as well as JoCoCo (on the -private- Jenkins server).


## current test matrix

| database  | Test OS  | database OS  | CI server  | unit tests  | Viewer integration tests  | Viewer-admin integration tests  | integration test container  | scan for vulnerable dependencies (OWASP scanner)  | java runtime  |
|-------------------|-------------|--------------|----------|---|---|---|------|---|------------|
|Oracle 12.2        |Ubuntu       |Oracle linux  |Jenkins   |☐ |☑ |☑ |Tomcat 7 |☑ |Oracle JDK 8 |
|PostgreSQL 9.6     |Ubuntu       |Ubuntu        |Travis-CI |☐ |☑ |☑ |Tomcat 7 |☐ |Open JDK 8   |
|PostgreSQL 9.6     |Ubuntu       |Ubuntu        |Travis-CI |☐ |☑ |☑ |Tomcat 7 |☐ |Oracle JDK 8 |
|MS SQL Server 2017 |Windows 2016 |Windows 2016  |AppVeyor  |☐ |☑ |☑ |Tomcat 7 |☐ |Oracle JDK 8 |
|HSQLDB             |Ubuntu/Windows            || all       |☑ |☐ |☐ |         |☐ |Oracle and Open JDK 8 |

This page may go out-of-date; the actual matrix can be distilled using the following files in the source:
- `Jenkinsfile`
- `.travis.yml`
- `appveyor.yml`

## future plans
Some things we need to add/expand on:
- expand the set of tested databases
- start testing on Java 11
- execute unit tests against deployment databases
- ...
