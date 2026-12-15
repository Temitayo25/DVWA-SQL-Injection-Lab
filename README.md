# DVWA SQL Injection Lab

A beginner-friendly, hands-on SQL injection lab performed in a local **Damn Vulnerable Web Application (DVWA)** environment using **Kali Linux** and **Docker**.

The exercise explores how unsafe handling of user input can affect SQL queries, and demonstrates common SQL injection testing concepts in an intentionally vulnerable application.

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

The original notes used the `vulnerables/web-dvwa` Docker image. The browser screenshots show DVWA accessed at `http://127.0.0.1:8080`, so the port mapping below matches that evidence:

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker

sudo docker pull vulnerables/web-dvwa
sudo docker run -d --name dvwa-lab -p 127.0.0.1:8080:80 vulnerables/web-dvwa
sudo docker ps
```

Open `http://127.0.0.1:8080` in the Kali browser. The supplied notes record the default lab login as:

- Username: `admin`
- Password: `password`

In DVWA, open **DVWA Security**, select **Low**, and submit. Use **Setup / Reset DB** if the application requests database initialisation, then open **SQL Injection**.

The low security setting is intentionally vulnerable and is used only to observe the behaviour in this isolated practice environment. Binding the container to `127.0.0.1` keeps the published port on the local machine rather than exposing it on all network interfaces.

To stop and remove the lab container:

```bash
sudo docker stop dvwa-lab
sudo docker rm dvwa-lab
```

## Methodology and observations

### 1. Understand the normal query

The DVWA SQL Injection page accepts a user ID. The application uses that input in a database query and returns matching user details.

A normal test with the value `1` returned a user record. This established a baseline for comparison with later tests.

![Normal query result](screenshots/01-normal-query.png)

### 2. Observe an error response

A single quote (`'`) was submitted as input. The page displayed an error/failed response in the lab. This can indicate that input is being incorporated into a SQL statement in an unsafe way.

An error by itself does **not** prove every detail of a vulnerability; it is an observation that should be investigated and confirmed safely.

![Single quote test](screenshots/02-single-quote-error.png)

### 3. Boolean-based testing

The notes then tested a Boolean condition intended to make the query's filter evaluate as true. The DVWA page returned multiple records in the observed lab.

This demonstrates the core risk: if input is concatenated directly into a SQL statement, an attacker may be able to change the logic of the query rather than supplying only a value.

![Boolean-based results](screenshots/04-boolean-based-results.png)

**Important technical clarification:** SQL operator precedence matters. `AND` is evaluated before `OR` in common SQL dialects. Therefore, a condition such as `A OR B AND C` is interpreted as `A OR (B AND C)`, not `(A OR B) AND C`. Whether a Boolean payload bypasses a particular login or filter depends on the exact query structure.

### 4. Identify the result-set column count with `ORDER BY`

The exercise used increasing column positions with `ORDER BY`. The first and second positions worked, while the third produced an error in the observed test.

This indicates that the displayed query's **result set** contains two columns. It does not establish how many columns exist in the underlying `users` table.

![ORDER BY column 1](screenshots/05-order-by-column-1.png)

![ORDER BY column 2](screenshots/06-order-by-column-2.png)

![Invalid ORDER BY column](screenshots/07-order-by-invalid-column.png)


### 5. Explore `UNION SELECT`

The notes used a `UNION SELECT` test to combine rows from another query with the original query's results. In the observed DVWA lab, the output displayed usernames and password-hash values in the two result positions.

For a `UNION` operation to work, the two `SELECT` statements must return the same number of columns, and their corresponding data types must be compatible.

![UNION query results](screenshots/09-union-data-results.png)

The values displayed in the password field are hashes, not necessarily plaintext passwords. Password hashes should still be treated as sensitive data.

### 6. Database fingerprinting

The final exercise used the database functions `database()` and `version()` to observe the current database name and database software version returned by the lab.

This is known as database fingerprinting. It can help an assessor understand the database technology in use, but identifying a product and version does not, by itself, prove that the system is exploitable.

![Database fingerprinting](screenshots/10-database-fingerprinting.png)

## Key findings

- User input that is inserted directly into SQL statements can change query behaviour.
- Database errors may reveal useful information about how an application handles input.
- Boolean-based injection can affect the logic of a query.
- `ORDER BY` testing can help determine the number of columns in a query's result set.
- `UNION SELECT` can expose data returned by another query when the conditions for a union are met.
- Database functions can disclose DBMS information such as the current database name and version.

## Recommended mitigations

Developers should:

1. Use parameterised queries or prepared statements instead of building SQL statements through string concatenation.
2. Apply least-privilege permissions to database accounts.
3. Avoid displaying raw database errors to end users; log diagnostic details securely on the server.
4. Validate input according to the expected type and business rules. Input validation is useful, but it is not a replacement for parameterised queries.
5. Store passwords using an appropriate password-hashing algorithm with unique salts; never store plaintext passwords.
6. Keep the database server and application dependencies supported and updated.

## Scope and limitations

- This was a guided, beginner-level exercise in DVWA's intentionally vulnerable **Low** security mode.
- The work demonstrates selected SQL injection concepts; it is not a full penetration test or a comprehensive security assessment.
- The observations are specific to the local lab and should not be generalised to every application or database.
- The screenshots are retained as practical evidence from the supplied exercise notes.

## Repository structure

```text
dvwa-sql-injection-lab/
├── README.md
├── documentation/
│   └── methodology-and-findings.md
└── screenshots/
    ├── 01-normal-query.png
    ├── 02-single-quote-error.png
    ├── ...
    └── 10-database-fingerprinting.png
```

## Learning outcome

This lab strengthened my understanding of how SQL queries are constructed, how unsafe input handling can introduce SQL injection vulnerabilities, how selected injection techniques behave in a controlled environment, and why secure database query practices matter.
