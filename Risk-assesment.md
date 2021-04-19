# Assets
Identified assets:
* Web application
* Database
* Maintenance service
* Logging service

Worth protecting:
* Web application
* Database
* Logging service

# Threat sources
Identified threat sources:
* Web application: SQL injection, cross site scripting
* Database: SQL injection through web application/API

# Risk analysis
|   | Insignificant  | Negligible  | Marginal  | Critical  | Catastrophic  |
|---|---|---|---|---|---|
| Certain  | 6  |  7 |  8 | 9  | 10  |
| Likely  | 5  | 6  |  7 | 8  |  9 |
| Possible  | 4  | 5  | 6  | 7  | 8  |
|  Unlikely | 3  | 4  | 5  | 6  | 7 |
|  Rare | 2  |  3 | 4  | 5  | 6  |

|  Id | Scenario  | Likelihood  | Impact  | Value  |
|---|---|---|---|---|
| 1 | Attacker performs SQL injection on web application | Rare |  Catastrophic |  6 |
| 2 | Attacker performs a cross-site scripting attack on web application |  Rare |  Critical | 5  |
| 3 | DOS | Rare | Marginal | 4 |
| 4 | Login bruteforce (unlimited login attempts) | Likely | Critical | 8 |
| 5 | Broken authentication |  Rare | Critical | 5 |
| 6 | Broken access control -DB (Rainbow table etc.) | Unlikely | Catastrophic | 7 |
| 7 | Broken access control -webpage | Rare | Negligible | 3 |
| 8 | Sensitive data exposure | Unlikely | Critical | 6 |
| 9 | Insufficient logging | Likely | Marginal | 7 |
| 10 | Insufficient monitoring | Certain | Negligible | 7 |
| 11 | Lost authentication secrets (SSH keys etc.) | Possible | Catastrophic | 8 |

# Measures to take against risks
* 1 and 2: Since input on the web application is sanitized these attacks should not occur and all reservations have already been taken regarding these risks.
* 3: Can’t prevent, heartbeat mitigate a little, giving other droplet opportunity to restart
* 4: Timeout ip after x failed attempts for y seconds
* 5: All secrets stored in vault, github secret,etc
* 6: Add trigger to stop drop database, delete or modify. Passwords are hashed. Salt could be added but decided not to implement.
* 7: Add more factors for authentication(bad for simulation), add shorter session timeout
* 8: Same as 5
* 9: Pen testing→ see if logging finds traces. Rule to check each day
* 10: Add alerts, rule to check each day. More dashboards not deemed necessary but could be added in order to have further monitoring. 
* 11: Password manager, backups in vault

