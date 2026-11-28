# Chrome / Windows failed-logon investigation

**Status:** Personal investigation; root cause is not independently proven.  
**Observed browser:** Google Chrome **158.0.8127.88 (Stable)**.  
**Observed OS:** Windows 10 (reported by the user; exact build not recorded).  
**Evidence date:** 2026-11-28 UTC in the exported XML.

## Summary

A Windows Security log export supplied for this investigation contains **12 Event ID 4625 record(s)**, of which **12** identify `chrome.exe` as the calling process. The Chrome process path recorded in the XML is:

```text
C:\Program Files\Google\Chrome\Application\chrome.exe
```

The Chrome-attributed records consistently report:

- Logon type: `2`
- Status: `0xc000006d`
- SubStatus: `0xc000006a`
- Authentication package: `Negotiate`
- Logon process: `Advapi`

The Windows status pair `0xC000006D / 0xC000006A` is consistent with a logon failure / wrong-password substatus. The event records directly establish that Windows attributed these failed logon attempts to `chrome.exe`. They do **not**, by themselves, prove why Chrome made the calls or prove that these records alone caused the user's lockout.

## User-observed symptoms

- Windows sign-in first displayed an account-locked message and later a PIN error (`0xC0000234` was reported on screen).
- The user could sign in to the Microsoft account website.
- Windows Safe Mode allowed access to the desktop.
- After a normal restart, password sign-in succeeded; the original Windows Hello PIN also worked again.
- The user reports one Chrome profile and no habit of creating additional profiles.
- The user reports no `msedge.exe` 4625 records in the inspected log view. This is limited to the records inspected and is not a comprehensive Edge test.

## Event-log evidence

The source XML contains **12** 4625 event(s), with **12** naming Chrome as the caller. The Chrome-attributed timestamps span:

- First: `2026-11-28T17:12:39.2474073Z`
- Last: `2026-11-28T17:27:58.8145880Z`

See [`evidence/sanitized-4625.xml`](evidence/sanitized-4625.xml) for one representative event with identifying values redacted.

The original EVTX and original XML are intentionally **not** included. The source XML contained a computer name, account name, SID, logon ID, process IDs, and event record IDs. Do not publish raw event logs without reviewing and sanitizing all events.

## Related upstream Chromium reports

These public Chromium reports describe closely matching behavior:

1. [Issue 541310282 — Regression: chrome.exe calls LogonUser with an invalid password on every launch, incrementing badPwdCount and locking out Windows accounts](https://issues.chromium.org/issues/541310282)
2. [Issue 562403601 — Chrome 153 fresh profile triggers failed Windows login; Chrome 152 does not](https://issues.chromium.org/issues/562403601)

The upstream reports describe Chromium calling Windows `LogonUser` with an empty password during a Windows password-status / device re-authentication check. The reported signature includes logon type 2 and substatus `0xC000006A`.

**Important distinction:** the upstream reports describe specific trigger conditions, including fresh profiles / startup paths. This user's report is on Chrome 158.0.8127.88 with a long-used single profile. The supplied log establishes Chrome-attributed failures, but this investigation has not independently verified the exact code path or reproduced the behavior on a clean test machine.

## What is confirmed vs. inferred

### Confirmed by supplied evidence / user report

- The supplied XML includes 12 4625 record(s) attributed to `chrome.exe`.
- The Chrome-attributed records show status `0xc000006d` and substatus `0xc000006a`.
- The recorded process path is the standard Chrome application path shown above.
- The user reports Chrome 158.0.8127.88 Stable and a single long-used profile.
- The user reports that Windows password and PIN sign-in recovered after a normal restart.

### Not yet confirmed

- That Chrome's blank-password probe is the exact code path in this case.
- That every Chrome-attributed 4625 record incremented the relevant account lockout counter.
- That Chrome alone caused the initial account lockout.
- That the issue reproduces on every launch or on all Chrome 158 installations.
- Whether a Chrome update or a specific feature-flag change resolves this user's case.

## Suggested follow-up tests

Only perform these if needed and avoid intentionally reaching the account-lockout threshold.

1. Record the exact Windows edition/build (`winver`) and Chrome version (`chrome://version`).
2. With Chrome fully exited, observe whether new Chrome-attributed 4625 records stop appearing.
3. If practical, compare a controlled launch with an existing profile versus a fresh temporary profile on a **test account**, not the primary Windows account.
4. Inspect nearby Security events for Event ID 4740 (account locked out) and 4776 (credential validation), if auditing is enabled.
5. Record whether any browser launch timestamps correlate with new 4625 records.
6. Re-test after updating Chrome, documenting the exact version and result.

Do not disable account-lockout protections, clear TPM, delete the browser profile, or repeatedly launch Chrome on the primary account merely to reproduce the issue.

## Suggested report title for Chromium

`Chrome 158 Stable generates repeated Windows Security 4625 events (LogonType 2, Advapi, Negotiate, 0xC000006A) on an existing single-user profile`

Before filing a new upstream issue, search the two linked reports and add a comment there if the behavior is the same. Include only sanitized evidence and state clearly that the profile was not newly created.

## Privacy

This repository intentionally contains a sanitized, minimal XML sample only. Do not commit:

- Original `.evtx` files
- Original unsanitized XML exports
- Email addresses, Windows account names, machine names, SIDs, logon IDs, process IDs, or unrelated event records
- Screenshots that expose personal identifiers

## Disclaimer

This is an independent user investigation, not an official Chromium diagnosis. Correlation between `chrome.exe` and Event 4625 is directly visible in the supplied XML; the precise Chromium code path and causal relationship to the lockout remain hypotheses pending upstream confirmation.
