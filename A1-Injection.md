# A1 Injection
## SQL Injection

### URL: http://localhost/mva/login.php [Issue #5](../issues/5)
* **Method:** POST
* **Parameter:** password, username
* **Payload:** ' or 1=1--'
* **Related Files:** [login.php](../blob/master/login.php) (32) & [libs/User.php](../blob/master/libs/User.php) (67)

### URL: http://localhost/mva/post.php [Issue #6](../issues/6)
* **Method:** POST
* **Parameter:** title, content, user_id
* **Payload:** '
* **Related Files:** [post.php](../blob/master/post.php) (26-28) & [libs/Article.php](../blob/master/libs/Article.php) (98-102)

### URL: http://localhost/mva/search.php [Issue #3](../issues/3)
* **Method:** GET
* **Parameter:** q
* **Payload:** '
* **Related File:** [search.php](../blob/master/search.php) (31)

### URL: http://localhost/mva/comment.php [Issue #4](../issues/4)
* **Method:** GET
* **Parameter:** article_id
* **Payload:** 20+union+select+2,3,version(),5,6
* **Related Files:** [comment.php](../blob/master/comment.php) (37) & [libs/Article.php](../blob/master/libs/Article.php) (24,82)

### URL: http://localhost/mva/comment.php [Issue #7](../issues/7)
* **Method:** POST
* **Parameter:** comment, article_id
* **Payload:** '
* **Related Files:** [comment.php](../blob/master/comment.php) (69) & [libs/Comment.php](../blob/master/libs/Comment.php) (61)

### URL: http://localhost/mva/article.php [Issue #9](../issues/9)
* **Method:** GET
* **Parameter:** id
* **Payload:** 3'+union+all+select+1,version(),3,4--+ll'
* **Related Files:** [article.php](../blob/master/article.php) (28,44) & [libs/Article.php](../blob/master/libs/Article.php) (24,82)

### URL: http://localhost/mva/signup.php [Issue #8](../issues/8)
* **Method:** POST
* **Parameter:** username, password
* **Payload:** '
* **Related File:** [signup](../blob/master/signup.php) (67)

## File Injection
### URL: http://localhost/mva/signup.php [Issue #10](../issues/10)
* **Method:** POST
* **Parameter:** avatar
* **Payload:** webshell
* **Related File:** [signup](../blob/master/signup.php) (55-58)
