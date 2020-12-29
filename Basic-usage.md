# Basic usage
PhpSession provides a simple syntax that will enable you to write session code in a more clear and understandable way.

## Creating a session
To create a session you can instantiate a new session object, fill it with data, and create it:
```php
<?php
use GuylianGilsing\PhpSession\Session;

$session = new Session("my_awesome_session");
$session->setData("some data...");
$session->create();
```

## Retrieving an already existing session
To retrieve an already existing session, you can use the static method `getExisting(YOUR NAME HERE)`:
```php
<?php
use GuylianGilsing\PhpSession\Session;

$session = Session::getExisting('my_awesome_session');
```