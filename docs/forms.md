# Forms

Contact and newsletter forms ship with PHP backends in `email-templates/`.

## Contact form

`email-templates/contact-form.php` reads the posted fields, sends the
message through PHPMailer and returns a JSON response.

```php
$to      = 'you@example.com';
$subject = 'New message from the website';
```

## Newsletter

`email-templates/subscribe-newsletter.php` validates the address and stores
or forwards it. Point the form `action` at the script and the backend works
as-is.

Both scripts require PHP 7.4+ and a configured mail transport.
