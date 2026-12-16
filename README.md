# DVWA SQL Injection Lab

A beginner-friendly, hands-on SQL injection lab performed in a local [Damn Vulnerable Web Application (DVWA)](https://github.com/digininja/DVWA) environment using Kali Linux and Docker.

I worked through how unsafe handling of user input can change a SQL query, and practised common SQL injection testing concepts against an intentionally vulnerable application.

> **Safety notice:** All testing documented here was performed against a deliberately vulnerable local lab. Do not test these techniques on websites, applications, databases, or systems unless you own them or have explicit written permission.

## Project objectives

- Understand the relationship between web applications, databases, and SQL.
- Observe how untrusted input can alter a dynamically constructed SQL query.
- Practise basic SQL injection concepts in DVWA.
- Explore Boolean conditions, error responses, `ORDER BY`, `UNION SELECT`, and database fingerprinting.
- Understand the security impact and the importance of secure query handling.

## Lab environment

| Component | Purpose |
|---|---|
| Kali Linux | Lab operating system |
| Docker | Runs DVWA in an isolated container |
| DVWA | Intentionally vulnerable web application |
| Web browser | Interacts with the local application |

## Lab setup

I used the `vulnerables/web-dvwa` Docker image and published it on `127.0.0.1:8080`:

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker

sudo docker pull vulnerables/web-dvwa
sudo docker run -d --name dvwa-lab -p 127.0.0.1:8080:80 vulnerables/web-dvwa
sudo docker ps
```

Then open `http://127.0.0.1:8080` in the Kali browser and log in with DVWA's default lab credentials (`admin` / `password`). In **DVWA Security**, select **Low** and submit. Use **Setup / Reset DB** if the application asks for database initialisation, then open **SQL Injection**.

The Low security level is intentionally vulnerable and is used only to observe behaviour in an isolated practice environment. Binding the container to `127.0.0.1` keeps the port on the local machine instead of exposing it on all network interfaces.

To stop and remove the lab container:

```bash
sudo docker stop dvwa-lab
sudo docker rm dvwa-lab
```

## Methodology and observations

### Summary of inputs

| Step | Input in the User ID field | What I was testing |
|---|---|---|
| 1 | `1` | Baseline behaviour |
| 2 | `'` | Error handling |
| 3 | `1' OR '1'='1` | Boolean logic |
| 4 | `1' ORDER BY 1#`, `1' ORDER BY 2#`, `1' ORDER BY 3#` | Number of result columns |
| 5 | `1' UNION SELECT user, password FROM users#` | Combining query results |
| 6 | `1' UNION SELECT database(), version()#` | Database fingerprinting |

### 1. Understand the normal query

The DVWA SQL Injection page accepts a user ID, uses it in a database query, and returns the matching user details. Entering `1` returned a user record. This gave me a baseline to compare later tests against.

```text
1
```

![Normal query result](screenshots/01-normal-query.png)

### 2. Observe an error response

I submitted a single quote:

```text
'
```

The page displayed an error response. That can indicate input is being placed into a SQL statement unsafely. An error alone doesn't prove every detail of a vulnerability. It is an observation to investigate and confirm safely.

![Single quote test](screenshots/02-single-quote-error.png)

![Error response](screenshots/03-error-response.png)

### 3. Boolean-based testing

Next I tested a condition designed to make the query's filter always true:

```text
1' OR '1'='1
```

The page returned multiple records. This shows the core risk: when input is concatenated directly into a SQL statement, an attacker can change the logic of the query instead of just supplying a value.

![Boolean-based results](screenshots/04-boolean-based-results.png)

**Technical note:** operator precedence matters. In common SQL dialects `AND` is evaluated before `OR`, so `A OR B AND C` is read as `A OR (B AND C)`, not `(A OR B) AND C`. Whether a Boolean payload bypasses a particular login or filter depends on the exact query structure.

### 4. Find the result-set column count with ORDER BY

I used increasing column positions with `ORDER BY`:

```text
1' ORDER BY 1#
1' ORDER BY 2#
1' ORDER BY 3#
```

Positions 1 and 2 worked, and position 3 produced an error. That indicates the query's result set has two columns. It doesn't say how many columns exist in the underlying users table.

![ORDER BY column 1](screenshots/05-order-by-column-1.png)

![ORDER BY column 2](screenshots/06-order-by-column-2.png)

![Invalid ORDER BY column](screenshots/07-order-by-invalid-column.png)

### 5. Explore UNION SELECT

Knowing the query returns two columns, I used `UNION SELECT` to combine rows from another query with the original results:

```text
1' UNION SELECT user, password FROM users#
```

The output showed usernames and password hash values in the two result positions. For a `UNION` to work, both `SELECT` statements must return the same number of columns with compatible data types.

![UNION query response](screenshots/08-union-query-response.png)

![UNION query results](screenshots/09-union-data-results.png)

The values in the password field are hashes, not plaintext passwords. Password hashes are still sensitive data and should be protected.

### 6. Database fingerprinting

Finally I used the `database()` and `version()` functions to see the current database name and the database software version:

```text
1' UNION SELECT database(), version()#
```

This is called database fingerprinting. It helps an assessor understand which database technology is in use, but knowing the product and version doesn't by itself prove a system is exploitable.

![Database fingerprinting](screenshots/10-database-fingerprinting.png)

## Key findings

- User input inserted directly into SQL statements can change query behaviour.
- Database errors can reveal information about how an application handles input.
- Boolean-based injection can alter the logic of a query.
- `ORDER BY` testing can help determine the number of columns in a result set.
- `UNION SELECT` can expose data from another query when the conditions for a union are met.
- Database functions can disclose DBMS details such as the database name and version.

## Recommended mitigations

Developers should:

1. **Use parameterised queries or prepared statements** instead of building SQL through string concatenation. This is the main fix.
2. **Apply least-privilege permissions** to database accounts.
3. **Hide raw database errors** from end users, and log diagnostic details securely on the server.
4. **Validate input** against the expected type and business rules. This helps, but it doesn't replace parameterised queries.
5. **Store passwords with a proper password-hashing algorithm** and unique salts. Never store plaintext passwords.
6. **Keep the database server and application dependencies supported and updated.**

## Scope and limitations

- This was a guided, beginner-level exercise in DVWA's intentionally vulnerable Low security mode.
- It demonstrates selected SQL injection concepts. It is not a full penetration test or a comprehensive security assessment.
- The observations are specific to this local lab and shouldn't be generalised to every application or database.

## Repository structure

```text
DVWA-SQL-Injection-Lab/
├── README.md
├── documentation/
│   └── methodology-and-findings.md
└── screenshots/
    ├── 01-normal-query.png
    ├── 02-single-quote-error.png
    ├── ...
    └── 10-database-fingerprinting.png
```

## What I learned

This lab strengthened my understanding of how SQL queries are built, how unsafe input handling creates SQL injection vulnerabilities, how selected injection techniques behave in a controlled environment, and why secure query practices such as parameterised queries matter.
