# Educational: SQL Injection (SQLi)

## Table of Contents

1. [What is SQL Injection?](#what-is-sql-injection)
2. [How SQL Injection Works](#how-sql-injection-works)
3. [Why it Matters](#why-it-matters)
4. [Mitigation and Best Practices](#mitigation-and-best-practices)
5. [SQL Injection in BeaverHealth](#sql-injection-in-beaverhealth)
    1. [Vulnerable Implementation: Patient Info Search](#vulnerable-implementation-patient-info-search)
    2. [Secure Implementation: Patient Info Search](#secure-implementation-patient-info-search)
6. [Examples of Good and Bad Practice](#examples-of-good-and-bad-practice)
7. [Additional Resources](#additional-resources) 

## What is SQL Injection?

SQL Injection (SQLi) is a vulnerability that allows attackers to interfere with the queries that an application makes to its database. It occurs when input data is improperly handled and inserted directly into a SQL query. A successful SQL injection attack can:

* Bypass authentication

* Access, modify, or delete sensitive data

* Execute administrative operations

* In some cases, compromise the entire system

SQL is short for Structured Query Language, a language used by most web applications to manage user data. When an application fails to properly filter or escape SQL statements that include user input, it opens the door for an attacker to manipulate queries in dangerous ways.

SQL injection is one of the most well-known web application security issues and remains a critical threat today.

## How SQL Injection Works

When user input is placed directly into a SQL query string, an attacker can inject additional SQL that alters the intended behavior of the query.

Example of a vulnerable query:
``` 
$username = $_POST['username'];
$password = $_POST['password'];

$query = "SELECT * FROM users WHERE username = '$username' AND password = '$password'";
```
Malicious input:

Username: ' OR '1'='1

Password: anything

Resulting query:
```
SELECT * FROM users WHERE username = '' OR '1'='1' AND password = 'anything'
```
This always returns true and lets the attacker log in without valid credentials.

## Why it Matters

SQL Injection vulnerabilities can lead to:

* Unauthorized access to protected data (e.g., patient records, financial info)

* Exposure or corruption of sensitive data

* Privilege escalation

* Full database or system compromise

Real-world incidents:

 * In 2009, a SQLi vulnerability at Heartland Payment Systems led to the theft of 130 million credit card numbers.

 * In 2018, attackers used SQLi to steal 500,000 customer records from British Airways.

According to the OWASP Top 10 (2021), injection vulnerabilities (like SQLi) are among the most critical security risks due to their frequency and impact.

## Mitigation and Best Practices

OWASP recommends the following strategies to prevent SQLi:

* Use parameterized queries or prepared statements

* Never construct SQL queries by directly including user input

* Use ORM tools (like Laravel’s Eloquent)

* Sanitize and validate all user input

* Limit DB permissions to only what's necessary

* Log suspicious input and enforce rate limits where applicable

## SQL Injection in BeaverHealth

In BeaverHealth, SQL Injection can be toggled on or off using a vulnerability switch. When ON, the application uses raw SQL with unsanitized input, making it vulnerable. We demonstrate this in the Patient Info Search feature.

Vulnerable Implementation: Patient Info Search
```
// App\Services\PatientInfoService.php

public function searchPatients(string $searchTerm, bool $sqliOn): array|Collection
{
    if ($sqliOn) {
        // Vulnerable raw SQL
        $sql = <<<SQL
            SELECT *
            FROM patient
            WHERE CONCAT(first_name, last_name) LIKE '%{$searchTerm}%'
        SQL;
        return DB::select($sql);
    }

    // Safe fallback
    return Patient::whereRaw(
        'CONCAT(first_name, last_name) LIKE ?',
        ["%{$searchTerm}%"]
    )->get();
}
```
Attack Example:
User enters: ' OR '1'='1
This Returns all patient records from the database.

Secure Implementation: Patient Info Search
```
public function searchPatients(string $searchTerm, bool $sqliOn): array|Collection
{
    return Patient::whereRaw(
        'CONCAT(first_name, last_name) LIKE ?',
        ["%{$searchTerm}%"]
    )->get();
}
```
This version uses parameterized queries with ? bindings, preventing user input from modifying SQL behavior.

## Examples of Good and Bad Practice

# Bad Practice

PHP (No validation):
```
$search = $_GET['search'];
$query = "SELECT * FROM patients WHERE name LIKE '%$search%'";
```
Node.js (No escaping):
```
app.get('/records', (req, res) => {
    db.query("SELECT * FROM patients WHERE name LIKE '%" + req.query.name + "%'", (err, rows) => {
        res.send(rows);
    });
});
```
Python (Raw query):
```
@app.route('/records')
def get_records():
    name = request.args.get('name')
    return db.engine.execute(f"SELECT * FROM patients WHERE name = '{name}'")
```
# Good Practice

PHP (Prepared statement):
```
$stmt = $pdo->prepare('SELECT * FROM patients WHERE name LIKE ?');
$stmt->execute(["%$search%"]);
```

Node.js (Parameterization):
```
app.get('/records', (req, res) => {
    db.query('SELECT * FROM patients WHERE name LIKE ?', [`%${req.query.name}%`], (err, rows) => {
        res.send(rows);
    });
});
```
Python (SQLAlchemy ORM):
```
Patient.query.filter(Patient.name.like(f"%{search}%")).all()
```

## Additional Resources

- [OWASP: SQL Injection Overview](https://owasp.org/www-community/attacks/SQL_Injection)  
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)  
- [Laravel Query Builder Documentation](https://laravel.com/docs/11.x/queries)
