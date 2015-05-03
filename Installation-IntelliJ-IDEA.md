Use gradle to generate the IDEA project files:

Add the idea plugin In `build.gradle`:
```
apply plugin: 'idea'
```

And run via command line;
```
gradle idea
```

After this, you can open your project via IDEA. We recomend you to install the PHP plugin with IDEA instead of using PHPStorm.

Then you can create [first application](Getting-started)