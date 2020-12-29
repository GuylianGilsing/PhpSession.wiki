## What is a factory?
When working with dependency injection (DI) having a singular entity that can create all your sessions based on a ruleset is quite handy. A factory allows you to register multiple configurations, and lets you create sessions based on a selected configuration.

## Creating a factory
You can create a factory by instantiating it:
```php
<?php
use GuylianGilsing\PhpSession\Creation\SessionFactory;

$factory = new SessionFactory;
```

## Adding configurations
You can add a configuration by using the `addConfiguration()` method:
```php
<?php
use GuylianGilsing\PhpSession\Configuration\Configuration;
use GuylianGilsing\PhpSession\Configuration\Rules\TimeoutRule;
use GuylianGilsing\PhpSession\Creation\SessionFactory;

// Create rules
$timeoutRule = new TimeoutRule(10);

// Create a new configuration
$config = new Configuration;
$config->addRule($timeoutRule);

$factory = new SessionFactory;
$factory->addConfiguration('loginConfig', $config);
```
**Note:** The factory automatically selects the first configuration that you add.

## Multiple configurations
When using multiple configurations, the `selectConfiguration()` method can be used to select a specific configuration to use when you want to create a session:
```php
<?php
use GuylianGilsing\PhpSession\Configuration\Configuration;
use GuylianGilsing\PhpSession\Creation\SessionFactory;

$configOne = new Configuration;
$configTwo = new Configuration;

$factory = new SessionFactory;
$factory->addConfiguration('conf1', $configOne);
$factory->addConfiguration('conf2', $configTwo);

$factory->selectConfiguration('conf1');
// Do stuff here...

$factory->selectConfiguration('conf2');
// Do stuff here...
```

## Creating a new session
When a factory contains a valid configuration, the `create()` method can be used to create a new session:

### With data
```php
<?php
use GuylianGilsing\PhpSession\Configuration\Configuration;
use GuylianGilsing\PhpSession\Configuration\Rules\TimeoutRule;
use GuylianGilsing\PhpSession\Creation\SessionFactory;

// Create rules
$timeoutRule = new TimeoutRule(10);

// Create a new configuration
$config = new Configuration;
$config->addRule($timeoutRule);

$factory = new SessionFactory;
$factory->addConfiguration('loginConfig', $config);
$session = $factory->create('my_session', "Some data...");
```

### Without data
```php
<?php
use GuylianGilsing\PhpSession\Configuration\Configuration;
use GuylianGilsing\PhpSession\Configuration\Rules\TimeoutRule;
use GuylianGilsing\PhpSession\Creation\SessionFactory;

// Create rules
$timeoutRule = new TimeoutRule(10);

// Create a new configuration
$config = new Configuration;
$config->addRule($timeoutRule);

$factory = new SessionFactory;
$factory->addConfiguration('loginConfig', $config);
$session = $factory->create('my_session');

// Adding data later...
$session->setData("Late data...");
$session->update();
```