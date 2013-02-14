# Home: Java ClassMate

## License
Project is licensed under Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0.txt)

## Documentation

* 0.8.0: [[JavaDoc | http://cowtowncoder.github.com/java-classmate/javadoc/0.8.0/]]
* 0.5.4: [[JavaDoc | http://cowtowncoder.github.com/java-classmate/javadoc/0.5.4/]]

## Artifacts

Most commonly artifacts are accessed using Maven, via Maven 2 repositories.
New releases are done using [[Sonatype Maven repository | http://oss.sonatype.org/index.html]],from which they are automatically copied (with an hour of delay) to the [[Central Maven repository | http://repo1.maven.org/]].
Here are quick links to the central Maven repository for manual downloading:

* 0.8.0: [[jar | http://repo2.maven.org/maven2/com/fasterxml/classmate/0.8.0/classmate-0.8.0.jar]]
* 0.5.4: [[jar | http://repo2.maven.org/maven2/com/fasterxml/classmate/0.5.4/classmate-0.5.4.jar]]

## Projects that use ClassMate

Here are some projects that are known to make use of ClassMate (often embedded using Shade plug-in):

* [Hibernate](http://www.hibernate.org/) (planned for version 5.x): ORM framework
* [jDBI](https://github.com/brianm/jdbi): Database access library
* [Netty](https://netty.io/): High-performance networking library -- MAY use ClassMate (or some subset of functionality) for version 4.x -- not yet decided.

## Related

ClassMate is not the only library that aims to help dealing with generic types. Others I am aware of are:

* [TypeTools](https://github.com/jhalterman/typetools)