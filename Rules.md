## What is a rule?
A rule is a piece of code that can be used to enable custom functionality based on sessions. For example, we can add a timeout rule that expires a session after 10 seconds.

## Creating your own rules
Since this package aims to be versatile, creating your own rule is as simple as implementing the `RuleInterface`:
```php
<?php
namespace GuylianGilsing\PhpSession\Configuration\Rules;

use GuylianGilsing\PhpSession\AbstractSession;

class TimeoutRule implements RuleInterface
{
    protected int $secondsUntilTimeout = 0;
    protected string $ruleKey = "timeout";

    /**
     * Creates a new timeout rule.
     * 
     * @param int $secondsUntilTimeout The time it takes to make the session 'timeout'. 
     */
    public function __construct(int $secondsUntilTimeout = 0)
    {
        if($secondsUntilTimeout > 0)
            $this->secondsUntilTimeout = $secondsUntilTimeout;
    }

    public function enforce(AbstractSession $session): void
    {
        $sessionName = $session->getName();
        if(isset($_SESSION[$sessionName]))
        {
            if(!isset($_SESSION[$sessionName]['_rules']))
                $_SESSION[$sessionName]['_rules'] = [];

            $_SESSION[$sessionName]['_rules'][$this->ruleKey] = time() + $this->secondsUntilTimeout;
        }
    }

    public function complies(AbstractSession $session): bool
    {
        $sessionName = $session->getName();

        if(!isset($_SESSION[$sessionName]))
            return false;

        if(!isset($_SESSION[$sessionName]['_rules']) || !isset($_SESSION[$sessionName]['_rules'][$this->ruleKey]))
            return false;

        if(!is_numeric($_SESSION[$sessionName]['_rules'][$this->ruleKey]))
            return false;

        $currentTime = time();
        if($currentTime > $_SESSION[$sessionName]['_rules'][$this->ruleKey])
            return false;

        return true;
    }
}
```

## Interface methods
### enforce()
The enforce method can be used to register a condition in the raw $_SESSION object.
```php
public function enforce(AbstractSession $session): void
{
    $sessionName = $session->getName();
    if(isset($_SESSION[$sessionName]))
    {
        if(!isset($_SESSION[$sessionName]['_rules']))
            $_SESSION[$sessionName]['_rules'] = [];

        $_SESSION[$sessionName]['_rules'][$this->ruleKey] = time() + $this->secondsUntilTimeout;
    }
}
```

### complies()
The complies method can be used to check if the condition of the rule is met.
```php
public function complies(AbstractSession $session): bool
{
    $sessionName = $session->getName();

    if(!isset($_SESSION[$sessionName]))
        return false;

    if(!isset($_SESSION[$sessionName]['_rules']) || !isset($_SESSION[$sessionName]['_rules'][$this->ruleKey]))
        return false;

    if(!is_numeric($_SESSION[$sessionName]['_rules'][$this->ruleKey]))
        return false;

    $currentTime = time();
    if($currentTime > $_SESSION[$sessionName]['_rules'][$this->ruleKey])
        return false;

    return true;
}
```