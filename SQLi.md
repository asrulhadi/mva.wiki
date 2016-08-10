# SQL Injection



| URL | Method | Page | Param | Payload | Files |
| --- |  :---: | ---  | --- | --- | --- |
|http://localhost/mva/login.php   |POST|login.php  | Password, Username | ' or 1=1--' | login.php (32), libs\User.php (49) |
|http://localhost/mva/post.php    |POST|post.php   | Title, Content, user_id | ' | post.php (26-28), libs\Article.php(92-95) |
|http://localhost/mva/search.php  |GET |search.php |q|'|search.php (22)
|http://localhost/mva/comment.php |POST|comment.php|comment, article_id|'|libs\Comment.php (61)
|http://localhost/mva/article.php |GET |article.php|id||libs\Article.php (92)|
