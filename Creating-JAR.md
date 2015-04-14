There are two way to create JAR file with your php code:

1. Use a simple way via Launcher class (read [here](Getting-started)).
2. Use gradle plugin + StandaloneLauncher class.  

We will consider the second way. Create a simple jphp project via build.gradle like shown in the first way.

**Change your `build.gradle`** 

```
ext {
    jphpVersion = "0.6.+"
}

buildscript {
    repositories {
        maven { url 'https://dl.bintray.com/dim-s/maven' }
        mavenCentral()
    }

    dependencies {
        classpath "org.develnext:jphp-gradle-plugin:0.6.+"
    }
}

apply plugin: 'php'
apply plugin: 'application'

repositories {
    maven { url 'https://dl.bintray.com/dim-s/maven' }
    mavenCentral()
}

dependencies {
    compile "org.develnext:jphp-runtime:$project.jphpVersion"

    compile "org.develnext:jphp-zend-ext:$project.jphpVersion" // legacy zend classes and functions
    compile "org.develnext:jphp-json-ext:$project.jphpVersion" // json support
    compile "org.develnext:jphp-xml-ext:$project.jphpVersion" // xml library
    compile "org.develnext:jphp-gdx-ext:$project.jphpVersion" // libgdx wrapper
    compile "org.develnext:jphp-jsoup-ext:$project.jphpVersion" // library for site parsing in jQuery style
}

mainClassName = 'php.runtime.launcher.StandaloneLauncher'
```

**Move `bootstrap.php` to `src/main/php` directory** (IMPORTANT!)

And run your app via `gradle run`.

To build JAR, use the `gradle dist` command and see the result in `build/` directories.

---

* This is experemental feature.

#### What about class loading?

In this case, you don't need use a class loader to using your classes. JPHP Gradle plugin create a class map and load your classes, functions and constants automatically.