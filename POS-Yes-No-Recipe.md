One common pattern is to provide the cashier with a yes/no prompt. In many cases it's asking them to simply confirm the action. Under the hood, this is implemented by repeating the same command twice in a row. The first time results in a prompt and if there is a second time that means the cashier pressed enter and the action should occur.

Let's extend the Hello World example to ask a question. Again we need a Parser. The command can once again be "Hello". The beginning of the definition is identical:
```php
class HelloWorldParser extends Parser
{
    public function check($str)
    {
        if ($str == 'HELLO') {
            return true;
        } else {
            return false;
        }
    }
}
```