# Insecure Direct Object Reference
## Insecure Form field
### URL: http://localhost/mva/post.php [Issues 18](../issues/18)
* **Method:** POST
* **Parameter:** user_id
It is possible to post an article on behalf other user

## Insecure parameter
### URL: http://localhost/mva/link.php [Issues 19](../issues/19)
* **Method:** GET
* **Parameter:** target
It is possible to manipulate the target to reach desired object
