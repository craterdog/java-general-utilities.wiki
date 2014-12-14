## Release 3.4 (December 2014)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-general-utilities%7C3.4%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-general-utilities/3.4/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-general-utilities/issues?q=milestone%3A%22December+2014%22)

#### Summary of Changes
Two new utility classes were added to this project:
 * A `UniversalHashFunction` class was added that supports a general hash function based on random seeds or pre-specified seeds. The algorithm used shoulds the approach defined by Martin Dietzfelbinger in his paper "A Reliable Randomized Algorithm for the Closest-Pair Problem".
 * A `NaturalComparator<T>` class was added that can be used to compare any two objects of the same type. It uses the objects' `compareTo(T object)` method if one exists, otherwise it compares the string versions of the two objects.

## Release 3.3 (October 2014)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-general-utilities%7C3.3%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-general-utilities/3.3/index.html)

#### Summary of Changes
 * This is the first stable release of the `java-general-utilities` project.