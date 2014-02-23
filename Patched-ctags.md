The PHP support of the current [ctags release (5.8)](http://ctags.sourceforge.net/) does not have support for new features of current PHP releases like namespaces, traits or old features like interfaces. Without support for these in the tag files the plugins accuracy and general usefulness greatly reduced if your code base use these features. Fortunately there's a [ctag fork](https://github.com/b4n/ctags/tree/better-php-parser) with a much improved php parser created by [@b4n](https://github.com/b4n) (Many kudos for this @b4n), that can provide much better tag files for the plugin to use.
The patched ctags sources can be found at the [/misc/ctags-better-php-parser.tar.bz2](https://github.com/shawncplus/phpcomplete.vim/blob/master/misc/ctags-better-php-parser.tar.bz2).

## Windows binary
There's a pre-build binary built from the patched source of ctags inside [/bin](https://github.com/shawncplus/phpcomplete.vim/blob/master/bin/) directory.

## Compiling from source
### Software you will need
1. gcc
2. make

On debian based systems the package `build-essential` will install what you need. On Fedora install `@development-tools`. If you are on windows, you can use the  [MinGW](http://www.mingw.org/) project that will provide the necessary binaries for the build.

### Building ctags from source
1. Download the sources:

        wget "https://github.com/shawncplus/phpcomplete.vim/blob/master/misc/ctags-better-php-parser.tar.bz2?raw=true" -O ctags-better-php-parser.tar.bz2
    Extract the sources (will create a directory called ctags)

        tar xvjf ctags-better-php-parser.tar.bz2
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

## Homebrew recipe for OSX users
OSX users can use homebrew with a custom formula to build and install the patched ctags. Use the following commands in terminal. This formula will only apply the [original patch](http://sourceforge.net/mailarchive/message.php?msg_id=30749245) posted to the ctags mailing list.

    cd /usr/local/Library/Formula
    curl https://gist.githubusercontent.com/cweagans/6141478/raw/aea352bf2914832515a5a1f3529e830c7b97c468/- | git apply
    brew install ctags --HEAD
This will patch the existing ctags Formula to include the new php parser patch too.
Kudos for [@cweagans](https://github.com/cweagans) for the Forumla patch and the snippet above.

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
