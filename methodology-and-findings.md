# Methodology and Findings

## 1. Background

A database stores information used by an application. Data is commonly organised into tables, with rows representing records and columns representing individual fields. SQL (Structured Query Language) is used to query and manage relational databases.

A web application may use SQL to retrieve a user record during a login or search operation. If an application inserts untrusted input directly into a SQL statement, that input may alter the structure or logic of the query. This weakness is known as SQL injection.

## 2. Basic SQL concepts covered

The exercise introduced these statements and operators:

| SQL element | Purpose |
|---|---|
| `SELECT * FROM users;` | Retrieves all columns and rows from `users`. |
| `SELECT username FROM users;` | Retrieves the `username` column. |
| `WHERE` | Filters rows according to a condition. |
| `AND` | Requires both conditions to be true. |
| `OR` | Requires at least one condition to be true. |
| `--` | Starts a single-line SQL comment in supported SQL dialects. |

## 3. Lab environment

- Operating system: Kali Linux
- Container platform: Docker
- Target application: Damn Vulnerable Web Application (DVWA)
- Target scope: Local DVWA instance only
- DVWA security level: Low

The source exercise's Docker command maps container port 80 to host port 80, while the screenshots show the browser using host port 8080. For reproducibility, the README uses a loopback-only mapping of `127.0.0.1:8080:80`.

## 4. Test sequence

### Test 1: Baseline query

A normal user ID value was submitted. The application returned the corresponding record. This provided a baseline response.

### Test 2: Single-quote input

A single quote was submitted. The page returned an error/failed response. This suggested that the input affected SQL parsing in the intentionally vulnerable lab.

### Test 3: Boolean condition

A Boolean-based test was performed. The lab returned multiple user records. The observation demonstrated how changing a query's logical condition can affect the rows returned.

SQL precedence note: `AND` has higher precedence than `OR` in common SQL dialects. A statement shaped like `A OR B AND C` is evaluated as `A OR (B AND C)`. The precise result therefore depends on the full query and its parentheses.

### Test 4: Result-set column enumeration

The exercise tested successive column positions using `ORDER BY`. Positions 1 and 2 worked, while position 3 produced an error. This supports the conclusion that the original query returned two columns.

This technique identifies the number of columns in the query's result set, not the total number of fields in the underlying database table.

### Test 5: UNION-based retrieval

A `UNION SELECT` test was used to combine output from a second query with the original query. The observed output contained usernames and password-hash values.

A `UNION` requires both `SELECT` statements to return the same number of columns, with compatible data types in corresponding positions.

### Test 6: Database fingerprinting

The functions `database()` and `version()` were used to retrieve the current database name and DBMS version from the lab.

This provides technology information. It does not independently establish that a known exploit applies or that the database is vulnerable to a separate issue.

## 5. Findings

1. Unsafe construction of SQL statements can allow user input to affect query logic.
2. Error responses may disclose information about how an application processes SQL input.
3. Boolean conditions can change which records a vulnerable query returns.
4. `ORDER BY` testing can reveal the number of columns in a query's result set.
5. `UNION SELECT` can combine results from separate queries when column counts and data types are compatible.
6. Database functions can reveal the current database name and software version.

## 6. Remediation

- Use parameterised queries/prepared statements.
- Apply least privilege to database accounts.
- Return generic error messages to users and keep detailed diagnostics in protected server logs.
- Validate input types and expected formats.
- Use secure password hashing rather than plaintext password storage.
- Maintain supported, patched database and application versions.

## 7. Limitations

This was a guided learning exercise against DVWA at Low security. It was not a full penetration test, and the observations are limited to the local practice environment. No claims are made about testing a production application or obtaining authorisation to test any external system.
