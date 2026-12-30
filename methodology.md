# Methodology

1. **Confirm scope:** Work only with the local bWAPP instance provided for the exercise.
2. **Check service availability:** Confirm that the local application opens in the browser.
3. **Identify technologies:** Record only information actually observed in response headers or application pages.
4. **Navigate the application:** Locate the SQL Injection (GET/Search) exercise.
5. **Establish baseline:** Submit ordinary search input (`iron man`) and record the request and response.
6. **Assess evidence carefully:** A successful ordinary search or HTTP 200 is not proof of SQL injection.
7. **Controlled verification:** Any further comparison must be non-destructive, instructor-approved, repeatable, and confined to the local lab. Do not modify or delete records.
8. **Report:** Separate verified observations, pending work, and hypothetical scenarios.

## Why reconnaissance comes first
Reconnaissance confirms the authorized target, identifies the exposed service and application technologies, and helps the tester select appropriate low-impact checks. It also reduces the risk of accidentally testing an unrelated system.
