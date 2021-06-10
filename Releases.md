### Release 3.8 (November 2015)

#### Quick Links
 * [Artifacts](https://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-general-utilities%7C3.8%7Cjar)
 * [Java Docs](https://craterdog.github.io/java-general-utilities/3.8/index.html)

#### Summary of Changes
The following changes were made to this project:
 * Updated parent pom dependencies to version 3.17.

### Release 3.7 (August 2015)

#### Quick Links
 * [Artifacts](https://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-general-utilities%7C3.7%7Cjar)
 * [Java Docs](https://craterdog.github.io/java-general-utilities/3.7/index.html)

#### Summary of Changes
The following changes were made to this project:
 * Updated parent pom dependencies to version 3.12.

### Release 3.6 (January 2015)

#### Quick Links
 * [Artifacts](https://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-general-utilities%7C3.6%7Cjar)
 * [Java Docs](https://craterdog.github.io/java-general-utilities/3.6/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-general-utilities/issues?q=milestone%3A%22January+2015%22)

#### Summary of Changes
The following changes were made to this project:
 * The `RandomUtils` class `SecureRandom generator` attribute was made public so that it can be shared by other classes that need and instance. This should help improve performance since initializing an instance of that class takes a while.
 * The parent `pom.xml` dependency was updated to use the latest (3.9) version. This increases all the parent dependencies to the latest (or nearly latest) versions of their dependencies. It also removed a dependency on the logback sfl4j implementation.

### Release 3.5 (December 2014)

#### Quick Links
 * [Artifacts](https://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-general-utilities%7C3.5%7Cjar)
 * [Java Docs](https://craterdog.github.io/java-general-utilities/3.5/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-general-utilities/issues?q=milestone%3A%22December+2014%22)

#### Summary of Changes
Two new utility classes were added to this project:
 * A `UniversalHashFunction` class was added that supports a general hash function based on random seeds or pre-specified seeds. The algorithm useds the approach defined by Martin Dietzfelbinger in his paper "A Reliable Randomized Algorithm for the Closest-Pair Problem".
 * A `NaturalComparator<T>` class was added that can be used to compare any two objects of the same type. It uses the objects' `compareTo(T object)` method if one exists, otherwise it compares the string versions of the two objects.

Fixed a [bug](https://github.com/craterdog/java-general-utilities/issues/3) in the `BaseXXUtils.encode(byte[] bytes)` methods so that it now encodes them into a single line.

### Release 3.3 (October 2014)

#### Quick Links
 * [Artifacts](https://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-general-utilities%7C3.3%7Cjar)
 * [Java Docs](https://craterdog.github.io/java-general-utilities/3.3/index.html)

#### Summary of Changes
 * This is the first stable release of the `java-general-utilities` project.
