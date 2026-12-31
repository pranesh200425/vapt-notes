# SQL Injection(SQLi): Retrieving DataBase Metadata and table using the UNION injection.
**Lab:** PortSwigger Web Security Academy

**Vulnerability:** Using UNION to execute queries to get DB data

**Steps and Payload:** find out the no. of columns a query returns. Then use the UNION command with SELECT to retrieve DB data.

1. Use the ORDER BY [i] command to find out the number of columns returned by the query.(increment i until you get an error).

2. Find the Datatype of the returned columns using SELECT NULL, NULL etc.,
   Assume we found that the query returns i columns. we need to have i times NULL to match the original query
   query' UNION SELECT NULL, NULL --
   replace the NULL with differenet datatypes. Eg. 'abc', 123.

3. Execute the attack. For eg to retrieve DB version in oracle
   'UNION SELECT NULL, banner FROM v$version--(oracle) 

**Result:** The attacker found out the DB type and its version.

**Impact:** The attacker can find vulnerabilities using the DB version and execute attacks.

**Fix:** we can use parameterized query to prevent these kinds of SQLi.
