For sending email you can use ```\components\Email``` class. It's using popular PHPMailer which is included in vendor directory.

# Templates

For choosing right template class Email count on magic method. That means if you call ```$clsEmail->sample()``` for example, class Email will be looking for template with name "sample".

Class Email is loading email templates from ```<project>/templates/email/<template name>``` and rendering them through ```\core\View```.

# Config

If you want to configure PHPMailer, you can use standard config file main.cfg.php with key "mailer". Config autoload method will execute and set everything on PHPMailer instance.

Sample configuration:

```php
'mailer' => [
    'isSMTP',
    'Host' => '172.28.3.9',
    'Port' => 25,
    'SMTPAuth' => false,
    'SMTPSecure' => false,
    'SMTPAutoTLS' => false
],
```
