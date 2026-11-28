# Related upstream reports

- [Chromium issue 541310282](https://issues.chromium.org/issues/541310282): Chrome calls `LogonUser` with an invalid password and can increment Windows account bad-password counters.
- [Chromium issue 562403601](https://issues.chromium.org/issues/562403601): Chrome 153 fresh-profile failed Windows logon report; includes a detailed explanation of the `CheckBlankPasswordWithPrefs()` path.

This investigation is related by event signature. It is not yet established that the same exact code path is responsible in the Chrome 158 existing-profile case.
