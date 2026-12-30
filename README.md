# Reconnaissance & SQL Injection: Web Security

**Minor Project | B.Tech Second Year | Nitte Meenakshi Institute of Technology (NMIT)**

## Overview
This project documents a controlled web-security learning exercise using **bWAPP (Buggy Web Application)** hosted locally in Docker. It covers reconnaissance concepts, HTTP request inspection, input-point identification, evidence handling, SQL injection reasoning, and remediation.

> **Scope and safety:** Practical testing is limited to the student's own local bWAPP lab (`localhost` / `127.0.0.1`). Do not test public websites or systems without explicit written authorization. Do not modify or delete data.

## Current verified practical status
A normal search for `iron man` was submitted to the bWAPP **SQL Injection (GET/Search)** page.

| Item | Observed value |
|---|---|
| Endpoint | `/bWAPP/sqli_1.php` |
| HTTP method | `GET` |
| Query parameters | `title=iron man`, `action=search` |
| HTTP status | `200 OK` |
| Remote address | `127.0.0.1:8080` |
| Content type | `text/html; charset=UTF-8` |
| Web server header | `Apache/2.4.71 (Debian)` |
| PHP header | `PHP/8.4.28` |
| Normal result | Iron Man, release 2008, character Tony Stark, genre action |

**Important:** This normal request is baseline evidence only. HTTP 200 and a normal search result do **not** prove SQL injection. The report clearly marks SQLi confirmation as pending because no controlled comparison evidence has yet been supplied.

## Repository contents
- `report/` - completed project report with five assessment questions and the available screenshot.
- `docs/` - project overview, methodology, and evidence checklist.
- `evidence/` - verified request details and evidence status.
- `screenshots/` - add additional genuine screenshots here as they are collected.

## Questions answered
The report covers all five assessment questions:
1. Reconnaissance and attack-surface mapping.
2. bWAPP SQL injection practical and baseline request.
3. Scenario-based pentester decision making.
4. Reconnaissance-to-SQLi workflow.
5. Professional vulnerability report (explicitly hypothetical, as required by the question's assumption).

## Before final submission
- Add genuine terminal screenshots/outputs for applicable authorized reconnaissance tasks.
- Add any instructor-approved, non-destructive SQLi comparison evidence only after performing it in the isolated lab.
- Verify personal academic details and the instructor's submission requirements.
- Do not change the SQLi status to “confirmed” unless repeatable evidence supports that conclusion.
