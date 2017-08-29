# Broken Authentication & Session Management
## Broken Authentication
### Logout is not working properly
Even if the user logout, the session can still be used if the cookies are conserved.

### No timeout for session
The session is valid for unspecified time.

## Broken Session Management
### Pages requiring authentication still can be viewed
Several pages can only be viewed after login, but still can be viewed even if not logged in.

Pages affected:
 * http://localhost/mva/post.php 
 * http://localhost/mva/admin.php

