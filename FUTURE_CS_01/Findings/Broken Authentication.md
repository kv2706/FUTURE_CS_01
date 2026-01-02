# Broken Authentication

## OWASP Category
A07 – Identification and Authentication Failures 

## Description
 The application allows authentication bypass due to weak authentication mechanisms and improper 
validation of user credentials..

## Proof of Concept
Payload used:
Email: ahmed@gmail.com 
Password: 123456 

## Impact
Unauthorized access to user and admin accounts 
Privilege escalation 

## Risk Level
High

## Recommendation
- Enforce strong password policies and account lockout after multiple failed login attempts. 
- Implement Multi-Factor Authentication (MFA) for privileged accounts. 
