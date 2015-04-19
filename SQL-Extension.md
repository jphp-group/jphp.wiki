To use sql extension, you should add `jphp-sql-ext` maven dependency (in `build.gradle`) and add JDBC driver dependency for your database product (SQLite, MySQL, PostgreSQL, etc).

For example (SQLite):

```groovy
dependencies {
    // ...
    
    compile 'org.develnext:jphp-sql-ext:<version>'
    compile 'org.xerial:sqlite-jdbc:3.8.7'
}
```