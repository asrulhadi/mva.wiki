# A1 Injection
## SQL Injection

### URL: http://localhost/mva/login.php
* **Method:** POST
* **Parameter:** password, username
* **Payload:** ' or 1=1--'
* **Related File**
  * [login.php](../../blob/master/login.php) (32) 
  * [libs/User.php](../../blob/master/libs/User.php) (49)

### URL: http://localhost/mva/post.php
* **Method:** POST
* **Parameter:** title, content, user_id
* **Payload:** '
* **Related File**
  * [post.php](../../blob/master/post.php) (26-28)
  * [libs/Article.php](../../blob/master/libs/Article.php) (92-95)

### URL: http://localhost/mva/search.php
* **Method:** GET
* **Parameter:** q
* **Payload:** '
* **Related File**
  * [search.php](../../blob/master/search.php) (22)

### URL: http://localhost/mva/comment.php
* **Method:** POST
* **Parameter:** comment, article_id
* **Payload:** '
* **Related File**
  * [libs/Comment.php](../../blob/master/libs/Comment.php) (61)

### http://localhost/mva/article.php
* **Method:** GET
* **Parameter:** id
* **Payload:** '
* **Related File**
  * [libs/Article.php](../../blob/master/libs/Article.php) (92)

