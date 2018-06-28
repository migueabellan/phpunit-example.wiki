# Ejemplo de uso phpunit con integración continua en Travis CI

### Crear un proyecto con phpunit
```sh
$ composer require phpunit/phpunit
```

### Crear el fichero tests/MyTest.php
```sh
<?php
 
namespace App\Tests;
use PHPUnit\Framework\TestCase;
 
class MyTest extends TestCase
{
    public function testPushAndPop()
    {
        $stack = array();
        $this->assertEquals(0, count($stack));
 
        array_push($stack, 'foo');
        $this->assertEquals('foo', $stack[count($stack)-1]);
        $this->assertEquals(1, count($stack));
 
        $this->assertEquals('foo', array_pop($stack));
        $this->assertEquals(0, count($stack));
    }
}
```

### Crear el fichero .travis.yml
```sh
language: php
php:
 - 7.1
before_script:
 - composer self-update
 - composer install --no-interaction
script: 
 - vendor/bin/phpunit tests/MyTest.php
```
