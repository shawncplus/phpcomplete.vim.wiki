# Replacing system provided ctags

If your operating system came with a ctags chances are that it's really outdated. For best results please install [ctags.io](https://ctags.io) version of exuberant-ctags.

# Using your new ctags

With your new ctags installed, you can use a bunch of newly supported flags to add extra fields to your tags. You can enable these when running ctags like this:
    
    cd /path/to/your/projects/root
    ctags -R --fields=+aimS --languages=php

* **-a**<br>
    Access (or export) of class members; Adds the `access` field like: `access: public`

* **-i**<br>
    Inheritance information; Adds the `inherits` field like: `inherits:RuntimeException,ExceptionInterface`
        
* **-m**<br>
    Implementation information; Adds the `implementation` field like: `implementation:abstract`

* **-S**<br>
    Signature of routine; Adds the `signature` field like: `signature:($a, $b)`

These extra fields will show up in the tag stack like this:
<pre>
6 F   f    handle            vendor/monolog/monolog/src/Monolog/Handler/NullHandler.php
             class:Monolog\Handler::NullHandler access:public signature:(array $record)
             public function handle(array $record)

</pre>
