# cybersecurity-learning-journey
My journey into cybersecurity — labs, notes, and projects - 
# Attemped portswigger's labs


# PortSwigger Labs – Authentication

## Overview
This folder contains learning notes and summaries from PortSwigger Web Security Academy labs related to authentication vulnerabilities.

## Lab Title
Authentication bypass via information disclosure

## Vulnerability Type
Authentication / Information Disclosure

## What I Learned
- How improper error messages can reveal sensitive information
- The importance of consistent authentication checks
- How attackers think when probing login mechanisms

## High-Level Approach (No Exploits)
- Observed application behavior during failed login attempts
- Identified information leakage through responses
- Used the leaked information to understand authentication flow weaknesses

## Defensive Takeaways
- Avoid verbose error messages
- Implement consistent authentication checks
- Monitor failed login attempts

## Tools Used
- Browser Developer Tools
- Burp Suite (Community)

## Status
✔ Lab completed
