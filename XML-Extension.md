- Since: **0.6.3**
- Dependency: `org.develnext:jphp-xml-ext`
- API: [http://jphp-docs.readthedocs.org/en/latest/api_en/php/xml/](http://jphp-docs.readthedocs.org/en/latest/api_en/php/xml/)

JPHP XML Library is an easy-to-user library for XML parsing and generation.

#### Usage

```php
use php\xml\XmlProcessor;

$processor = new XmlProcessor();
$document = $processor->parse('<product><name>Hello</name></product>');

$name = $document->get('/product/name'); // Use xpath expression.
```