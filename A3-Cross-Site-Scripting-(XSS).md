# Cross Site Scripting
## Reflective
### URL: http://localhost/mva/search.php [Issues 12](../issues/12)
* **Method:** GET
* **Parameter:** q
* **Payload:** <b onmouseover=alert('Wufff!')>click me!</b>
* **Related File:** [search.php](../blob/master/search.php) (38)

## Persistent
### URL: http://localhost/mva/post.php [Issues 13](../issues/13)
* **Method:** POST
* **Parameter:** title, content
* **Payload:** Try+to+hack+<script>alert(document.cookie);</script>
* **Related Files:** [post.php](../blob/master/post.php) (31) & [libs/Article.php](../blob/master/libs/Article.php) (96-100)

### URL: http://localhost/mva/comment.php [Issues 14](../issues/14)
* **Method:** POST
* **Parameter:** comment
* **Payload:** <script>alert(document.cookie);</script>
* **Related File:** [comment.php](../blob/master/comment.php) (30)

### URL: http://localhost/mva/signup.php [Issues 15](../issues/15)
* **Method:** POST
* **Parameter:** username
* **Related File:** [signup](../blob/master/signup.php) (67)
* **Note:** The script is executed in various page where the article appear such as index.php, article.php & comment.php

### URL: http://localhost/mva/index.php
* **Method:** GET
* **Note:** Result from XSS being injected from post.php & signup.php
* **Related File:** [index.php](../blob/master/index.php) (34) & [libs/Article.php](../blob/master/libs/Article.php) (...)

### URL: http://localhost/mva/article.php
* **Method:** GET
* **Note:** Result from XSS being injected from post.php, signup.php & comment.php
* **Related File:** [article.php](../blob/master/article.php) (43-50) & [libs/Article.php](../blob/master/libs/Article.php) (...)

