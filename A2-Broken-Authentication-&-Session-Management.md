# Broken Authentication & Session Management
## Broken Authentication
### Logout is not working properly [Issues 16](../issues/16)
Even if the user logout, the session can still be used if the cookies are conserved.

### No timeout for session
The session is valid for unspecified time.

## Broken Session Management
### Pages requiring authentication still can be viewed [Issues 17](../issues/17)
Several pages can only be viewed after login, but still can be viewed even if not logged in.

Pages affected:
 * http://localhost/mva/post.php 
 * http://localhost/mva/admin.php

