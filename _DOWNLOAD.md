- Install JDK or JRE ([here](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html))
- (Optinal) Download Gradle, unzip and add the gradle bin path to the `PATH` variable
- Write `build.gradle` as shown [here](/wiki/Getting-started) and follow the instructions.

---

### Using with Maven

> [![Download](https://jitpack.io/v/org.develnext/jphp.svg)](https://jitpack.io/#org.develnext/jphp)

If you want to use JPHP in your applications written with Java, you can include it via Maven:

```xml
<!-- Add the JCenter Repository -->
<repository>
   <id>jitpack</id>
   <name>jitpack</name>
   <url>https://jitpack.io</url>
</repository>

<dependency>
   <groupId>org.develnext.jphp</groupId>
   <artifactId>jphp-core</artifactId>
   <version>0.9.1</version>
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
  maven { url "https://jitpack.io" }
}

dependencies {
  compile 'org.develnext.jphp:jphp-core:0.8.+'
}
```

### Using SNAPSHOT version

Use our maven repository to import a new snapshot version of JPHP and its modules. Last version is `0.9.0-SNAPSHOT`.

```xml
<repository>
   <id>DevelNext Repo</id>
   <url>http://maven.develnext.org</url>
</repository>


<dependency>
   <groupId>org.develnext.jphp</groupId>
   <artifactId>jphp-core</artifactId>
   <version>0.9.2-SNAPSHOT</version>
</dependency>
```