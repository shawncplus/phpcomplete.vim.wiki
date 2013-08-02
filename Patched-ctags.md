The PHP support of the current [ctags release (5.8)](http://ctags.sourceforge.net/) does not have support for new features of current PHP releases like namespaces, traits or old features like interfaces. There's a [patch](http://sourceforge.net/p/ctags/patches/83/) available that reimplements PHP support from scratch that have vastly improved language feature support and more robust in parsing, more details on the [mailing list](http://sourceforge.net/mailarchive/message.php?msg_id=30749245).
If you want to use the patch you will have to build a new ctags binary from source with the patch applied.

## Windows binary
There's a pre-build binary built from the patched source of ctags inside [/bin](https://github.com/shawncplus/phpcomplete.vim/blob/master/bin/) directory.

## Homebrew for OSX users
OSX users can use homebrew with a custom formula to build and install the patched ctags. Use the following commands in terminal.

    cd /usr/local/Library/Formula
    curl https://gist.github.com/cweagans/6141478/raw/aea352bf2914832515a5a1f3529e830c7b97c468/- | git apply
    brew install ctags --HEAD
This will patch the existing ctags Formula to include the new php parser patch too.
Kudos for [@cweagans](https://github.com/cweagans) for the Forumla patch and the snippet above.

## Compiling from source
### Software you will need
1. svn
2. gcc
3. autoconf

On debian based systems the package `build-essential` will install most of these, on the top of that install `subversion` and `autoconf`. On Fedora install `@development-tools`. If you are on windows, you can use the  [MinGW](http://www.mingw.org/) project that will provide the necessary binaries for the build.

### Building ctags with the patch
1. Download the current trunk of ctags with svn:

        svn checkout https://svn.code.sf.net/p/ctags/code/trunk ctags-trunk
2. Download and apply the patch:

    The original patch uses `'...'` in the signature field when string parameters are detected. I think this is suboptimal so i changed the patch to include the full string in the place of the `...`.

    **Use the patched-patch**:

        cd ctags-trunk
        wget https://gist.github.com/complex857/5693196/raw/14a770b436b5116eb22ec65492d8c0e8a4271210/0000-PHP-parser-rewrite-full-string-parameters.patch
        svn patch 0000-PHP-parser-rewrite-full-string-parameters.patch

    **OR Use the Original patch**:

        cd ctags-trunk
        wget http://sourceforge.net/p/ctags/patches/_discuss/thread/3a930d9f/1405/attachment/0000-PHP-parser-rewrite.patch
        patch -p1 < 0000-PHP-parser-rewrite.patch

3. Compile ctags

        autoconf
        autoheader
        ./configure
        make
4. Install ctags:
    
        sudo make install
    or if you don't have sudo set up

        su -c 'make install'
    By default, ctags will install under /usr/local/ (at least on unix like systems).
5. Check your installed ctags
    Run `ctags --version` and if you see `Exuberant Ctags Development` you are probably running your newly built ctags binary.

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
