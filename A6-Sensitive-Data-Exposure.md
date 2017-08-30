# Sensitive Data Exposure
## Storage
### Password Stored in DB [Issues 21](../issues/21)
Password stored in plain text. Must use salt + hash for store<br>
Common algorithms include pbkdf2, bcrypt, scrypt

## Transit
### Password Transmitted
Best practice to transmit the password encrypted ==> https<br>


