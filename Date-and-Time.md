There is a few classes to work with date, time and timezones:

- [`php\time\Time`](http://jphp-docs.readthedocs.org/en/latest/api_en/php/time/Time/) to work with datetime.
- [`php\time\TimeZone`](http://jphp-docs.readthedocs.org/en/latest/api_en/php/time/Time/) to work with timezones.
- [`php\time\TimeFormat`](http://jphp-docs.readthedocs.org/en/latest/api_en/php/time/Time/) to parse and format time.

### Zend -> JPHP

- `DateTime` -> `Time`, `TimeZone`
- `time` -> `Time::seconds()` unix time in seconds (UTC), `Time::now`, `Time::today`
- `???` -> `Time::millis()` unix time in milliseconds
- `microtime(1)` -> `Time::millis() / 1000`
- `strtotime` -> `TimeFormat::parse`
- `date` -> `TimeFormat::format`

### Examples

**How to format a date**

```php
use php\time\Time;

$time = Time::now();
echo $time->toString('d-m-Y');

// or you can use TimeFormat 

$tf = new TimeFormat('d-m-Y');
echo $tf->format(Time::now());
```


