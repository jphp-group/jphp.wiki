Use gradle to generate IDEA project files:

Add idea plugin In `build.gradle`:
```
apply plugin: 'idea'
```

And run via command line;
```
gradle idea
```

After this, you can open your project via IDEA. We recomend to install PHP plugin with IDEA instead of using PHPStorm.

Then you can create [first application](Getting-started)