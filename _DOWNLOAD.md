You do not need to download something to try JPHP! 

---


- Install JDK or JRE ([here](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html))
- (Optinal) Download Gradle, unzip and add the gradle bin path to the `PATH` variable
- Write `build.gradle` as shown [here](/wiki/Getting-started) and follow the instructions.

---

### Using with Maven

> [ ![Download](https://api.bintray.com/packages/dim-s/maven/jphp-compiler/images/download.svg) ](https://bintray.com/dim-s/maven/jphp-compiler/_latestVersion)

If you want to use JPHP in your applications written with Java, you can include it via Maven:

```xml
<!-- Add the JCenter Repository -->
<repository>
   <id>central</id>
   <name>bintray</name>
   <url>http://jcenter.bintray.com</url>
</repository>

<dependency>
   <groupId>org.develnext</groupId>
   <artifactId>jphp-core</artifactId>
   <version>0.8.0</version>
</dependency>
```

JPHP has additional extensions for XML, GUI, etc. You can include it via changing `artifactId`:

- `jphp-xml-ext` - XML
- `jphp-swing-ext` - GUI, Swing
- `jphp-json-ext` - JSON
- `jphp-zend-ext` - zend functions and classes
- `jphp-jsoup-ext` - jsoup wrapper for parsing sites
- `jphp-mail-ext` - sending mail via smtp
- `jphp-webserver-ext` - http web server based on jetty/tomcat and spring mvc
- `jphp-sql-ext` - for SQL databases, like PDO, JDBC, etc.
- `jphp-orientdb-ext` - for OrientDB (embedded, like MongoDB).
- `jphp-compress-ext` - for reading and writing zip, tar, jar archives.

### Using with Gradle

```groovy
repositories {
  jcenter();
}

dependencies {
  compile 'org.develnext:jphp-core:0.8.+'
}
```