# Reproduction and validation plan

Do not use the user's primary Windows account to deliberately reproduce account lockout.

## Safe observations

1. Record the exact Windows build (`winver`) and Chrome version (`chrome://version`).
2. Note the time when Chrome starts and exits.
3. Fully exit Chrome and verify no `chrome.exe` process remains.
4. Observe whether new Chrome-attributed 4625 events continue.
5. Check whether Event 4740 appears near the reported lockout time.
6. If a controlled profile comparison is needed, use a disposable Windows test account in a VM or test machine with a recovery path. Do not set an intentionally low lockout threshold on a primary account.

## Data to attach upstream

- Sanitized representative 4625 XML event.
- Chrome version and channel.
- Windows edition/build.
- Whether the profile was existing or fresh.
- Whether Event 4740 was observed.
- Whether Chrome-exited observation stopped new Chrome-attributed events.

Do not attach raw EVTX exports or unredacted Security logs.
