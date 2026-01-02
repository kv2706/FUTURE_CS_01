# Reflected Cross-Site Scripting (XSS)

## OWASP Category
A03: Injection

## Description
Stored/Reflected Cross-Site Scripting vulnerability allows an attacker to inject malicious JavaScript 
code into the application, which is executed in the victim’s browser.

## Proof of Concept
Payload used:
 GET /rest/products/search?q=<iframe src=javascript:alert(1)> HTTP/1.1 
Host: 127.0.0.1:3000  

## Impact
Stealing user session cookies 
Performing actions on behalf of authenticated users 
Session hijacking 

## Risk Level
High

## Recommendation
- Validate user input
- Encode output before rendering
