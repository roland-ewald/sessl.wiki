## Developer Guide

### How to compile, extend, and release

* We use [Maven 3](http://maven.apache.org) to build the project. If you want to contribute a new binding for a simulation system (let's call it `mysim`), just create a directory `sessl-mysim` and define a new module for the project (for this, you need to add it to the `modules` section of the parent `pom.xml`). In case `mysim` is implemented in a JVM-compatible language, add the required JARs to the Maven dependencies and put them online before you issue a pull request (or, if that's easier for you, you can also mail them; we will include them in the Maven repository at `http://sessl.org/maven`). Needless to say, you will need to have the rights to do so, i.e. you have either developed `mysim` for yourself or it is already freely available.

* The [Maven Scala plugin](http://scala-tools.org/mvnsites/maven-scala-plugin) is used, so you can compile SESSL by executing `mvn scala:compile scala:testCompile` in the root directoy.

* Each module (except `sessl-release`, which is only used to join everything for a release) already contains an [Eclipse](http://eclipse.org) `.project` file; in case you use Eclipse this should simplify the import as Scala/Maven projects. The recommended setup is [Eclipse Indigo](http://www.eclipse.org/downloads/packages/release/indigo/sr2) (the package `Eclipse IDE for Java Developers` has Maven support already installed) and the [ScalaIDE](http://scala-ide.org) plug-in (make sure you use the versions for Scala 2.10).

* In general, the rules of the [Scala Style Guide](http://docs.scala-lang.org/style) should be followed (this is not always the case yet, but when in doubt you should follow to the recommendations given there).

* Currently, we use [JUnit](http://junit.org) for testing. Please make sure your tests can execute in any test environment (or are skipped if the environment is different).

* To make your own release, you can use the [Maven release plugin](http://maven.apache.org/plugins/maven-release-plugin). Just execute `mvn release:prepare -Dsessl.source.repository=.` --- afterwards, update to the now-tagged release changeset and run `mvn install`. You should now find a releasable `zip` file in the `target` directory of `sessl-release`.

* If anything else is unclear, [just get in touch](mailto:roland.ewald@acm.org).

### Scala Setup

As SESSL is an _embedded_ domain-specific language, a major advantage is that IDEs with Scala support offer features like code completion, auto formatting, and syntax highlighting out-of-the-box.

If you are new to [[http://scala-lang.orgScala]], getting a running setup might be a bit cumbersome.

Here is a setup that should work:

* Install [Eclipse Juno (4.2) for Java Developers](http://www.eclipse.org/downloads/packages/release/juno/sr2), preferably Service Release 2
* Install [Scala 2.10.2](http://www.scala-lang.org/download)
* Install [Scala IDE 3.0.1 for Eclipse Juno](http://scala-ide.org/download/current.html) (update site: http://download.scala-ide.org/sdk/e38/scala210/stable/site)
* Install Eclipse helper plugin to improve m2e's handling of Scala projects, use this update site: [http://alchim31.free.fr/m2e-scala/update-site]
* Go to `Window > Preferences`, choose `Scala > Compiler` and deactivate checkbox `withVersionClasspathValidator` under `Build manager` (this will be fixed soon, some SESSL dependencies are compiled with older Scala versions and this will otherwise cause compile errors)
* Import the SESSL modules of interest as Maven projects