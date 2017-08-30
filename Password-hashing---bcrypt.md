# Password Hashing
## PHP Functions
Password can be stored securely using hash function. In PHP (>5.5.0), the function [password_hash](http://php.net/manual/en/function.password-hash.php) can be used. Example:

```php
<?php
$pass_hash = password_hash("rasmuslerdorf", PASSWORD_DEFAULT);
?>
```

To verify, use [password_verify](http://php.net/manual/en/function.password-verify.php). Example:
```php
<?php
$hash = '$2y$07$BCryptRequires22Chrcte/VlQH0piJtjXl.0t1XkA8pw9dMXTpOq';

if (password_verify('rasmuslerdorf', $hash)) {
    echo 'Password is valid!';
} else {
    echo 'Invalid password.';
}
?>
```

For compatibility, refer [ircmaxell/password_compat](https://github.com/ircmaxell/password_compat)

