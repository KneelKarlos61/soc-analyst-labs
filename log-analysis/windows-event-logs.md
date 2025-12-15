# Windows Event Log Analysis

## Objective
Understand how Windows Event Logs are used in a SOC to detect suspicious
authentication activity.

## Logs Reviewed
- Security Event Log
- Event IDs:
  - 4624 (Successful logon)
  - 4625 (Failed logon)

## Scenario
Multiple failed logon attempts were observed from a single source
within a short period of time.

## Analysis
Event ID 4625 entries showed repeated failed authentication attempts.
This can indicate:
- Brute-force attacks
- Credential stuffing
- Misconfigured services

By reviewing timestamps, usernames, and logon types,
it is possible to determine whether the activity is malicious
or a false positive.

## SOC Relevance
Tier 1 analysts commonly investigate failed logon alerts.
The goal is to determine if escalation is needed or if the
activity can be safely closed.

## Next Steps
- Correlate with source IP address
- Check for successful logons following failures
- Review endpoint and firewall logs
