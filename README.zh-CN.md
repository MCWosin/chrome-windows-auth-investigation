# Chrome / Windows 失败登录调查

**项目性质：** 个人技术调查，尚非官方根因结论。  
**浏览器版本：** Google Chrome **158.0.8127.88 Stable**。  
**证据日期：** 导出的 XML 中为 2026-11-28 UTC。

## 摘要

用户提供的 Windows Security XML 导出文件包含 **12 条 Event ID 4625**，其中 **12 条将调用方进程标记为 `chrome.exe`**。记录中的进程路径为：

```text
C:\Program Files\Google\Chrome\Application\chrome.exe
```

Chrome 对应事件中可见的认证特征：

- Logon Type：2
- Status：0xc000006d
- SubStatus：0xc000006a
- Authentication Package：Negotiate
- Logon Process：Advapi

`0xC000006D / 0xC000006A` 与登录失败 / 密码错误子状态相符。日志直接证明 Windows 将这些失败登录请求归因于 `chrome.exe`，但单凭这些记录不能证明 Chrome 为什么发起调用，也不能证明这些事件单独导致了账户锁定。

## 用户报告的现象

- Windows 登录界面曾显示账户锁定提示，之后出现 PIN 错误（用户报告屏幕上出现 `0xC0000234`）。
- 微软账户网站可以正常登录。
- 安全模式可以进入桌面。
- 正常重启后，Windows 密码登录恢复，原 PIN 也恢复可用。
- 用户一直使用单一 Chrome 配置文件，没有新建多个配置文件的习惯。
- 用户称检查到的日志视图中没有 `msedge.exe` 的 4625 记录；这不等于完成了全面 Edge 对照测试。

## 事件日志证据

源 XML 共包含 **12 条 4625 事件**，其中 **12 条的调用方进程为 Chrome**。Chrome 相关事件时间范围：

- 最早：`2026-11-28T17:12:39.2474073Z`
- 最晚：`2026-11-28T17:27:58.8145880Z`

脱敏代表性事件见 [`evidence/sanitized-4625.xml`](evidence/sanitized-4625.xml)。

本仓库不包含原始 EVTX 或未脱敏 XML。原始 XML 包含计算机名、账户名、SID、登录 ID、进程 ID 和事件记录 ID。未经逐项审查，不应公开原始事件日志。

## 相关 Chromium 上游报告

以下公开 Chromium 报告描述了高度相似的行为：

1. [Issue 541310282 — Chrome 启动时以错误密码调用 LogonUser，可能累计 badPwdCount 并锁定 Windows 账户](https://issues.chromium.org/issues/541310282)
2. [Issue 562403601 — Chrome 153 新配置文件触发 Windows 失败登录；Chrome 152 不触发](https://issues.chromium.org/issues/562403601)

上游报告描述 Chromium 在 Windows 密码状态 / 设备重新认证检查中，使用空密码调用 Windows `LogonUser`。报告中的事件特征包括 Logon Type 2 和 SubStatus `0xC000006A`。

**重要区别：** 上游报告讨论了特定触发条件，包括新配置文件或启动路径。本案例使用 Chrome 158.0.8127.88，且用户长期使用同一个配置文件。当前日志能证明失败认证请求由 Chrome 进程发起，但尚未独立验证具体代码路径，也没有在干净测试机上复现。

## 已确认与待验证事项

### 已确认

- 用户提供的 XML 中有 12 条 4625 事件将调用方标记为 `chrome.exe`。
- Chrome 相关记录的 Status 为 `0xc000006d`，SubStatus 为 `0xc000006a`。
- 记录中的 Chrome 进程路径如上。
- 用户报告的 Chrome 版本为 158.0.8127.88 Stable，长期使用单一配置文件。
- 用户报告正常重启后 Windows 密码和 PIN 均恢复。

### 尚未确认

- 本案例是否确实执行了 Chromium 的空密码探测代码路径。
- 每条 Chrome 4625 是否都计入相关账户锁定计数器。
- 初始账户锁定是否完全由 Chrome 导致。
- 是否所有 Chrome 158 安装或每次启动都会复现。
- 更新 Chrome 或调整特定功能开关能否解决本案例。

## 后续验证建议

如有必要，仅在避免触发账户锁定的前提下进行：

1. 记录 Windows 版本与内部版本号（`winver`）及 Chrome 版本（`chrome://version`）。
2. 完全退出 Chrome 后，观察新的 Chrome 4625 是否停止出现。
3. 如需对比现有配置文件与新临时配置文件，应使用测试账户，不要使用主要 Windows 账户做高频复现。
4. 检查相近时间是否存在 Event ID 4740（账户锁定）和 4776（凭据验证）事件。
5. 记录浏览器启动时间与新 4625 事件是否相关。
6. 更新 Chrome 后记录准确版本和测试结果。

不要为了复现问题而关闭账户锁定保护、清除 TPM、删除浏览器配置文件，或在主要账户上反复启动 Chrome。

## 建议提交给 Chromium 的标题

`Chrome 158 Stable generates repeated Windows Security 4625 events (LogonType 2, Advapi, Negotiate, 0xC000006A) on an existing single-user profile`

提交新 Issue 前，先检查上述两个上游报告；如果属于同一问题，优先在已有报告下补充信息。只提交脱敏证据，并明确说明本案例不是新建配置文件。

## 隐私说明

仓库只包含经过脱敏的最小 XML 样本。不要提交原始 `.evtx`、未脱敏 XML、邮箱、Windows 账户名、计算机名、SID、登录 ID、进程 ID 或无关事件。

## 免责声明

这是独立用户调查，不是 Chromium 官方诊断。`chrome.exe` 与 Event 4625 的关联直接存在于用户提供的 XML 中；具体 Chromium 代码路径以及它与账户锁定之间的因果关系仍待上游确认。
