# Verified Baseline Evidence

## Browser request
`http://localhost:8080/bWAPP/sqli_1.php?title=iron+man&action=search`

- Request method: GET
- Status: 200 OK
- Remote address: 127.0.0.1:8080
- Content type: text/html; charset=UTF-8
- Server: Apache/2.4.71 (Debian)
- X-Powered-By: PHP/8.4.28
- Query parameter `title`: iron man
- Query parameter `action`: search

## Application result
The ordinary search returned the Iron Man record:
- Title: Iron Man
- Release: 2008
- Character: Tony Stark
- Genre: action

## Interpretation
This proves that the normal search workflow completed and provides a baseline. It does not prove SQL injection. The available evidence does not include a controlled SQLi comparison or other conclusive database-specific behavior.

## Evidence source
The screenshot included in the PDF report is the available bWAPP screenshot. Add other screenshots only when genuinely captured from the lab.
