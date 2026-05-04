PHP is a procedural language — it won’t call your `Deferred`'s processing function automatically. For your promises to resolve, you’ll need an event loop to run the pending processes.

This could be a simple loop like:

```php
while($runner->hasPendingTasks()) {
	$runner->tick();
}
```

For production use, consider using a solution built for looping PHP. [PHP.GT/async][gt-async] is the complementary library for handling asynchronous looping, which is built to coordinate these tasks efficiently in real-world PHP environments.

To set up an example loop using PHP.GT/async, create a new Timer...

```php
use Gt\Async\PeriodicTimer;

$timer = new PeriodicTimer(0.1, true);
$timer->addCallback(function() {
	echo ".";
});
```

...attach the Timer and your Deferred to the Loop...

```php
use Gt\Async\Loop;

$loop = new Loop();
$loop->addTimer($timer);

/** @var GT\Promise\Deferred $deferred This is the Deferred object you created. **/

$loop->addDeferredToTimer($deferred);
```

...and once everything is completed, you can run the loop, and everything will run asynchronously as the timer ticks:

```php
$loop->run();
```

***

For a complex real-world codebase that heavily uses Async and Promises, please see [PHP.GT/Fetch][gt-fetch], a non-blocking HTTP client that replicates the web standard Fetch protocol in PHP.

[gt-async]: https://www.php.gt/async
[gt-fetch]: https://www.php.gt/fetch
