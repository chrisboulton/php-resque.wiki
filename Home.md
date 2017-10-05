### Go Workers

You can use go workers that register and run jobs just like a php worker.

[https://www.goworker.org](https://www.goworker.org/)

### Demo PHP Client
The code below will add jobs that the demo go worker on goworker.org will read.

    <?php

    require 'vendor/autoload.php';

    Resque::setBackend('localhost:6379');
    echo Resque::enqueue('hello', 'Hello');
    ?>