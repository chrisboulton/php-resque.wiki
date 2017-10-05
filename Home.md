### Go Workers

You can use go workers that register and run jobs just like a php worker.

[https://www.goworker.org](https://www.goworker.org/)

Demo PHP Client

    <?php

    require 'vendor/autoload.php';

    Resque::setBackend('localhost:6379');
    echo Resque::enqueue('hello', 'Hello');
    ?>