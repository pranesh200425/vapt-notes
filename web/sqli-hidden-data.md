# SQL Injection(SQLi) : Hidden data
**Lab:** PortSwigger Web Security Academy

**Vulnerability:** Retrieving hidden data with injecting SQL when querying the DataBase. This can be achieved either by injecting in the input or in the parameters of the URL query

**Steps and Payload:** We can comment out the conditions after the input given by the user. 

Scenario: if a query needs to get some products with a condition

actual query - SELECT * FROM products WHERE category = 'Accessories' AND released = 1 when the payload is normal - "/filter?category=Accessories"

SQLi query - SELECT * FROM products WHERE category 'Accessories'-- ' AND released = 1. when the payload is "/filter?category=Accessories'--"

the user can comment out the query condition with a single quote and two hyphen('--)

**Result:** with this injection the query returned all the accessories including the unreleased products.

**Impact:** This vulnerability will result in access to hidden data or retrieval of unauthorized data.

**Fix:** we can used parameterized query to prevent these kinds of SQLi.
