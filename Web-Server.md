- Since: **0.6.7**
- Dependency: 'org.develnext:jphp-webserver-ext'

There is an jphp extension to develop web servers (http and https). 


### Usage

```php
use php\webserver\WebRequest;
use php\webserver\WebResponse;
use php\webserver\WebServer;

$server = new WebServer();

$server->setPort(8080);
$server->setIsolated(true);
$server->setHotReload(true);

$server->setRoute(function (WebRequest $request, WebResponse $response) {
    echo "Hello World!";
});

$server->addStaticHandler([
    'path' => '/assets/**',
    'location' => 'classpath:/assets/'
]);
$server->run();
```