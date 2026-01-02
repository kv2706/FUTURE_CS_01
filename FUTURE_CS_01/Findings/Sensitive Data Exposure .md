# Sensitive Data Exposure 

## OWASP Category
A02 – Cryptographic Failures 

## Description
 The application exposes sensitive information due to improper security controls, such asa  lack of 
 encryption or insecure data handling. 

## Proof of Concept
Sensitive data (tokens, passwords, or user details) visible in: 
HTTP responses 
Browser Developer Tools 

## Impact
Exposure of user credentials 
Account takeover 
Violation of data privacy 

## Risk Level
Medium to High 

## Recommendation
- Encrypt sensitive data at rest and in transit using strong cryptographic algorithms. 
- Avoid storing sensitive information in plain text or client-side storage.
