The PHP support of the current [ctags release (5.8)](http://ctags.sourceforge.net/) does not have support for new features of current PHP releases like namespaces, traits or old features like interfaces. Without support for these in the tag files the plugins accuracy and general usefulness greatly reduced if your code base use these features. 

Fortunately there's some effort to revive it named the [universal-ctags](https://ctags.io/) with a much improved php parser, that can provide much better tag files for the plugin to use. This page describes the install of an older [fork of ctags](https://github.com/b4n/ctags/tree/better-php-parser) created by [@b4n](https://github.com/b4n) (Many kudos @b4n), but either of these should work better than the last stable exuberant-ctags. Both of these have the same command line interface so the use of them is the same.

The patched ctags sources can be found at the [/misc/ctags-5.8_better_php_parser.tar.gz](https://github.com/shawncplus/phpcomplete.vim/raw/master/misc/ctags-5.8_better_php_parser.tar.gz).

## Windows binary
There's a pre-build binary built from the patched source of ctags inside [/bin](https://github.com/shawncplus/phpcomplete.vim/blob/master/bin/) directory.

## Compiling from source
### Software you will need
1. gcc
2. make

On debian based systems the package `build-essential` will install what you need. On Fedora install `@development-tools`. If you are on windows, you can use the  [MinGW](http://www.mingw.org/) project that will provide the necessary binaries for the build.

### Building ctags from source
1. Download the sources:

        wget "https://github.com/shawncplus/phpcomplete.vim/raw/master/misc/ctags-5.8_better_php_parser.tar.gz" -O ctags-5.8_better_php_parser.tar.gz
    Extract the sources (will create a directory called ctags)

        tar xvf ctags-5.8_better_php_parser.tar.gz
2. Compile ctags

        ./configure
        make
3. Install ctags:
    
        sudo make install
    or if you don't have sudo set up

        su -c 'make install'
    By default, ctags will install under /usr/local/ (at least on unix like systems).
4. Check your installed ctags
    Run `ctags --version` and if you see `Exuberant Ctags Development` you are probably running your newly built ctags binary.

## Homebrew formula for OSX users
OSX users can use homebrew with a custom formula to build and install the patched ctags. Use the following commands in terminal.

    curl https://raw.githubusercontent.com/shawncplus/phpcomplete.vim/master/misc/ctags-better-php.rb > /usr/local/Library/Formula/ctags-better-php.rb
    brew install ctags-better-php

This formula will build the patched sources from [the source bundle under `misc/`](https://github.com/shawncplus/phpcomplete.vim/raw/master/misc/ctags-5.8_better_php_parser.tar.gz).
You might need to write out the `/usr/local/bin/ctags` depending on your `$PATH` when invoking the newly built binary.
If homebrew complains that there's already a `"ctags"` (built previously from the original `ctags` formula) follow the instructions and run `brew link --overwrite ctags-better-php` to replace it.

# Using patched ctags
With the newly patched ctags binary, you can use a bunch of newly supported flags to add extra fields to your tags. You can enable these when running ctags like this:
    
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
