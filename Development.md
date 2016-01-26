#### Source code
This page summarizes the requested information to use application whit source code support (e.g. build application, debug application, trouble shooting, etc..).

#### Requirement

* JDK 8
* Scala 2.11+
* Sbt 0.13.9+

In term of IDE there are no prerequisite, I have used both IntelliJ and Eclipse, for sure each IDE has its procedure/plugin to support Scala/Sbt and demand them study to obtain a good working background.

I have used a lot *sbt* as shell command and I suggest its study as good way to improve comprehension of Scala ecosystem (from developing to release). I suppose in this page that *scala* and *sbt* command are included into path resolution without any version conflict.

#### Build

This section describes the most used shell command during application developer. It is based on *sbt* and it is not intended to be exhaustive on this tool. For further information take a look to this [page](http://www.scala-sbt.org/0.13/docs/index.html).

| Command | Description | Prerequisite |
| :------------|:---------------| :-----|
| sbt clean test | build and execute test |  |
| sbt clean coverage test | as above with coverage report |  |
| sbt clean it:test | build and execute integration test | available Selenium Grid* |
| sbt clean coverage it:test | as above with coverage report | available Selenium Grid* |
| sbt assembly | build the "fat" release jar | |

\* into test code is supposed a grid available @ "http://localhost:4444/wd/hub"

#### Debug

TBC

#### Trouble shooting tips

TBC