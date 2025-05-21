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

- Bypass authentication  
- Access, modify, or delete sensitive data  
- Execute administrative operations  
- In some cases, compromise the entire system

SQL injection is one of the most well-known web application security issues and remains a critical threat today.

---