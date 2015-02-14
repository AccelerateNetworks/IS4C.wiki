POS relies heavily on [class auto-loading](http://php.net/manual/en/function.spl-autoload-register.php). This means typically the only file that needs to be included is the autoloader. POS' autoloader is **pos/is4c-nf/lib/AutoLoader.php**.

POS expects most files to contain a class corresponding to the file's name - that is, a file named "Foo.php" should define a class named "Foo". POS also load 