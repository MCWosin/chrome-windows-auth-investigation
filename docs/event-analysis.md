# Event analysis

## Observed fields

The supplied XML contains 12 Chrome-attributed 4625 event(s) out of 12 total 4625 event(s).

Distinct values in Chrome-attributed records:

- `ProcessName`: `C:\Program Files\Google\Chrome\Application\chrome.exe`
- `LogonType`: `2`
- `Status`: `0xc000006d`
- `SubStatus`: `0xc000006a`
- `AuthenticationPackageName`: `Negotiate`
- `LogonProcessName`: `Advapi`

## Interpretation

The Windows event records identify Chrome as the calling process and show a failed interactive logon attempt with a wrong-password substatus. This is a strong match to the symptom signature in Chromium issue 541310282 and issue 562403601.

The supplied records do not establish the exact API call, Chromium feature path, or whether the account-lockout threshold was crossed because of these attempts. Event 4740 and/or credential-validation evidence would help establish the lockout relationship.

## Important caution

Do not state that Chrome 158 is universally affected or that the user's account lockout is conclusively caused by the Chromium regression. The accurate wording is:

> The user's Windows Security log contains repeated Event 4625 failures attributed to chrome.exe, with LogonType 2 and SubStatus 0xC000006A. This signature closely matches public Chromium reports, but the exact trigger and causal link to the lockout remain to be confirmed.
