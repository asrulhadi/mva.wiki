# Use & Login
## What are the users?
| User | Password |
|------|----------|
|Alice |p455w0rd  |
|Bob   |DualPhone |
|Eve   |Hacker    |

# Database
## ERROR 1698 (28000): Access denied for user 'xxx'@'localhost'
Make sure the user exist. See [configs/settings.php](../blob/master/configs/settings.php "Db Setting")

Create necessary user by issuing command
```shell
$ mysql -u root < create_user.sql
```


