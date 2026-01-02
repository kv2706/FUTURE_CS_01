# SQL Injection 

## OWASP Category
A03: Injection

## Description
SQL Injection vulnerability allowing authentication bypass. 

## Proof of Concept
Payload used:
 ' OR 1=1 – 

## Impact
Administrative account takeover.

## Risk Level
High

## Recommendation
- Use prepared statements and parameterized queries. 
- Enforce HTTPS across the application. 
- Store authentication tokens in HttpOnly and Secure cookies. 
