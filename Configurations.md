## What is a configuration?
A configuration enables you to add more complex functionality to your session object. It is nothing more than a set of rules that are being enforced when you pass a session into it.

## Creating a configuration
To create a configuration you can simply instantiate a new configuration object:
```php
<?php
use GuylianGilsing\PhpSession\Configuration\Configuration;

$config = new Configuration;
```

## Adding rules to the configuration
You can add a rule by calling the `addRule()` method:
```php
<?php
use GuylianGilsing\PhpSession\Configuration\Rules\TimeoutRule;
use GuylianGilsing\PhpSession\Configuration\Configuration;

// Define rules
$timeoutRule = new TimeoutRule(10);

$config = new Configuration;
$config->addRule($timeoutRule);
```
By default, this package comes with the following rules:
* GuylianGilsing\PhpSession\Configuration\Rules\TimeoutRule

## Enforcing rules
Enforcing rules is a fancy way of saying that every rule can run its own setup. When the `TimeoutRule` is instantiated, an integer needs to be passed to specify the lifetime of a session in seconds. When that rule gets enforced, it will register a new key in the `$_SESSION` object that specifies a timestamp. This timestamp is used to check if the session has timed out.

Enforcing all rules can be done with the `enforeRules()` method:
```php
<?php
use GuylianGilsing\PhpSession\Configuration\Rules\TimeoutRule;
use GuylianGilsing\PhpSession\Configuration\Configuration;
use GuylianGilsing\PhpSession\Session;

// Get an existing session
$session = Session::getExisting('my_session');

// Define rules
$timeoutRule = new TimeoutRule(10);

$config = new Configuration;
$config->addRule($timeoutRule);

// Enforce the rules
$config->enforceRules($session);
```

## Check if a session complies with the rules
Complying with rules is just a fancy way of saying that we check if all the rules are still valid on a session.

Checking if a session complies with the configuration rules can be done with the `compliesWithRules()` method:
```php
<?php
use GuylianGilsing\PhpSession\Configuration\Rules\TimeoutRule;
use GuylianGilsing\PhpSession\Configuration\Configuration;
use GuylianGilsing\PhpSession\Session;

// Get an existing session
$session = Session::getExisting('my_session');

// Define rules
$timeoutRule = new TimeoutRule(10);

$config = new Configuration;
$config->addRule($timeoutRule);

// Enforce the rules
$config->enforceRules($session);

$complies = $config->compliesWithRules($session);
var_dump($complies) // should be "true"
```