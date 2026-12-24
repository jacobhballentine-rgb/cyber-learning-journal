# PortSwigger Web Security Academy: SQL Injection

**Platform:** PortSwigger Web Security Academy\
**Category:** Web Application Security / Penetration Testing\
**Difficulty:** Easy\
**Date completed:** 2026-10-13

## 1. Objective

Complete two introductory SQL injection labs in a controlled environment
to gain practical experience identifying and exploiting unsafe handling
of user input in SQL queries.

## 2. Scenarios

### Scenario 1: Retrieving unreleased products

The first lab contained a SQL injection vulnerability in a
product-category filter. When a user selected a category, the
application performed a query similar to:

``` sql
SELECT * FROM products
WHERE category = 'Gifts' AND released = 1
```

The objective was to modify the query's behavior so that the application
displayed one or more unreleased products.

### Scenario 2: Authentication bypass

The second lab contained a SQL injection vulnerability in the login
function. The objective was to use the vulnerability to log in as the
administrator account.

## 3. Investigation Methodology

### Scenario 1

I began by exploring the lab application and testing the product filters
to understand how they behaved. I initially was unsure where to attempt
the injection, but realized that I could manipulate the parameters in
the browser's address bar.

My first attempt appended a single quote followed by a comment marker to
the URL. This partially worked by revealing hidden items in the lab, but
it did not complete the exercise.

After further testing, I modified the injection to use an `OR` condition
that evaluated as true. This completed the lab and demonstrated how
changing a SQL query's logical conditions can affect the results
returned by an application.

### Scenario 2

In the second scenario, I identified the username field as a likely
injection point. My initial attempt used `administrator'` as the
username, but this did not complete the lab.

I then considered how the password field interacted with the
application's authentication logic. After further testing, submitting
empty quotation marks in the password field satisfied the lab's
completion requirements.

This reinforced the importance of considering how multiple
user-controlled inputs can interact with the underlying SQL query.

## 4. Key Findings

-   The product-category filter was vulnerable to input that changed the
    logic of its SQL query.
-   A crafted condition could cause the application to return unreleased
    products.
-   The login function was also vulnerable to SQL injection, allowing
    the lab's administrator authentication check to be bypassed.
-   Testing both username and password inputs helped reveal how the
    authentication query handled user-supplied values.

## 5. Technical Explanation

SQL injection occurs when an application incorporates user-supplied
input into a SQL statement in a way that allows the input to alter the
query's intended structure or logic.

A simplified authentication query might look like this:

``` sql
SELECT * FROM users
WHERE username = 'bread'
AND password = 'bluecheese';
```

The application uses the supplied username and password to determine
whether a matching account exists. If the application constructs the
query unsafely, specially crafted input may change how the database
evaluates the conditions.

In the second lab, I tested the username field with an input targeting
the administrator account. My first attempt did not complete the lab, so
I continued testing and found that the password field also affected the
result.

The exercise demonstrated how unsafe query construction can undermine
authentication checks. In a real application, SQL injection may expose
data or permit unauthorized access, depending on the query, database
permissions, and application behavior.

## 6. Security Impact

Depending on the vulnerable query and the database account's
permissions, SQL injection may allow an attacker to:

-   Bypass application authentication.
-   Retrieve unauthorized database records.
-   Access sensitive information, including account data.
-   Modify or delete records.

The affected assets may include the vulnerable web application, its
underlying database, user account information, and other records
accessible through the application's database connection.

## 7. Mitigation and Detection

### Preventive controls

-   Use parameterized queries or prepared statements so user input is
    treated as data rather than executable SQL.
-   Avoid constructing SQL statements through string concatenation.
-   Apply least-privilege permissions to database accounts.
-   Handle database errors securely.

### Detection opportunities

-   Review application and database logs for unusual query errors or
    suspicious input patterns.
-   Monitor authentication activity for unexpected or anomalous login
    behavior.
-   Investigate suspicious requests in the context of the affected
    application and database.

### Recommended remediation

Replace unsafe query construction with parameterized queries or prepared
statements. Review other application code paths that process user input
to determine whether the same coding pattern exists elsewhere.

## 8. Lessons Learned

I learned how to perform SQL injection in a controlled environment. I
had studied SQL injection in high school and college, but had not
previously applied the techniques in a hands-on lab.

The exercises helped me better understand how user input can alter SQL
query logic and why parameterized queries are an important defensive
measure.

## 9. References

-   PortSwigger Web Security Academy:
    https://portswigger.net/web-security/sql-injection
