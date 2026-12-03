# Incident Investigation Report

**Incident title:** Repeated Failed Login Attempts – FINANCE-PC-01

**Investigation type:** Windows Security Log Analysis

**Affected account:** `james.ade`

**Affected computer:** `FINANCE-PC-01`

**Event IDs:** 4625 (Failed Logon), 4624 (Successful Logon)

**Investigation status:** Completed

**Initial assessment:** Suspicious activity requiring verification; no confirmed compromise.

## 2. Timeline and Technical Evidence

The Splunk investigation identified the following events on 27 November 2026:

| Time | Event ID | Description |
|---|---|---|
| 08:00:12 | 4624 | Successful interactive logon |
| 08:14:03–08:15:08 | 4625 | Five failed interactive logon attempts |
| 08:16:02 | 4624 | Successful interactive logon |

**Additional findings:**

- All seven events involved the account `james.ade`.
- All events occurred on `FINANCE-PC-01`.
- All logons were Type 2 (Interactive).
- All five failed attempts recorded status code `0xc000006d` (STATUS_LOGON_FAILURE).
- The five failed attempts were associated with `C:\Windows\System32\winlogon.exe`.
- No source IP address was recorded in the available events.
- No other account had failed logon events on the affected computer in the dataset.

**Timing:** The final failed attempt occurred 54 seconds before the subsequent successful logon.

## 3. Investigation Outcome

The repeated failed logons initially warranted investigation. However, the available evidence did not establish unauthorised access.

The account owner confirmed that the failed attempts resulted from repeatedly entering an incorrect password. A review of the available endpoint activity identified no unusual behaviour following the successful logon.

The incident was therefore assessed as a **likely legitimate user error**, with no confirmed account compromise.

## 4. Recommended Actions

1. Document the user's confirmation and investigation findings.
2. Close the alert as a likely legitimate login issue.
3. Continue monitoring the account for unusual authentication activity.
4. Escalate if repeated failures recur or additional suspicious activity is identified.

## 5. Investigation Limitations

- Source IP information was unavailable in the examined events.
- The conclusion was based on the available simulated dataset and the user's confirmation.
- The absence of suspicious activity in the reviewed records does not prove that no other security issue exists.

## 6. Conclusion

This investigation demonstrated how Windows Security Events and Splunk can be used to examine repeated failed logons, identify affected accounts and systems, assess authentication patterns, and make evidence-based incident response decisions.
