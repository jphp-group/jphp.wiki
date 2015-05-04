Apache + mod_php is a traditional way to use php on the web. You can use the [`php\webserver\WebServer`](http://jphp-docs.readthedocs.org/en/latest/api_en/php/webserver/WebServer/) class from the `jphp-webserver-ext` extension if you want to develop a web application with JPHP, you do not need to use Apache, Ngnix or something else to implement a web app with JPHP.

WebServer is an embedded server which implemented with [Tomcat](http://tomcat.apache.org/), [Jetty](http://eclipse.org/jetty/) and [Spring Boot](http://projects.spring.io/spring-boot/). We will consider how to use the webserver classes to run your web app implemented with pure PHP.

### WebServer

The next example will be more clear if you know how to implement an http server in node.js:

```php
use php\webserver\WebServer;
use php\webserver\WebRequest;
use php\webserver\WebResponse;

$server = new WebServer();
$server->setPort(8080); // http port, localhost:8080

$server->setIsolated(true); // each request will be executed in an isolated environment
$server->setHotReload(true); // each request will be executed in an environment with the hot reload option

// Add a route rule for static resources - css, js, images 
$server->addStaticHandler([
    'path'      => '/assets/**',
    'location' => 'classpath:/assets/',
    'gzip'       => true
]);

// set the route callback for http requests
$server->setRoute(function(WebRequest $request, WebResponse $response) {
       echo "Hello World!";
});

// finally run
$server->run();
```

After this, your app will be available at the `http://localhost:8080/` url.