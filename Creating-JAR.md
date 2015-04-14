There are two way to create JAR file with your php code:

1. Use a simple way via Launcher class (read [here](Getting-started)).
2. Use gradle plugin + StandaloneLauncher class.  

We will consider the second way. Create a simple jphp project via build.gradle like shown in the first way.

**Change your `build.gradle`** 

```
def jphpVersion = "0.6.2"

buildscript {
    repositories {
         maven { url 'https://dl.bintray.com/dim-s/maven' }
         mavenCentral()
    }

    dependencies {
         classpath "org.develnext:jphp-gradle-plugin:$jphpVersion"
    }
}

apply plugin: 'php'
apply plugin: 'application'

repositories {
    maven { url 'https://dl.bintray.com/dim-s/maven' }
    mavenCentral()
}

dependencies {
    compile "org.develnext:jphp-zend-ext:$jphpVersion" // legacy zend classes and functions
    compile 'org.develnext:jphp-json-ext:$jphpVersion' // json support
    compile 'org.develnext:jphp-xml-ext:$jphpVersion' // xml library
    compile 'org.develnext:jphp-gdx-ext:$jphpVersion' // libgdx wrapper
    compile 'org.develnext:jphp-jsoup-ext:$jphpVersion' // library for site parsing in jQuery style
}

mainClassName = 'php.runtime.launcher.StandaloneLauncher'
```

And run your app via `gradle run`.


To build JAR, use the `gradle dist` command and see the result in `build/` directories.