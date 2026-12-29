# SQL Injection(SQLi) : Login Bypass Authentication
**Lab:** PortSwigger Web Security Academy

**Vulnerability:** Bypass login authentication using a boolean.

**Steps and Payload:** We can bypass login authentication using boolean logic.

actual query - SELECT * FROM Users WHERE username = 'username' AND password = "password". when the username and password is actually a appropriate string that has been entered by the user then the Database would be able to verify it properly.

SQLi Login Bypass query - SELECT * FROM Users WHERE username = 'username'-- ' AND password = password. when we add SQL comment with a single quote to the username the query ignored the password and gave the access.

**Result:** By using this logic the attacked bypassed the authentication.

**Impact:** In this SQLi the attacker was able to gain access to the unauthorized account.

**Fix:** we can used parameterized query to prevent these kinds of SQLi.
