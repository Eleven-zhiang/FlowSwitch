<p align="center"><img src="assets/flowswitch.png" width="72" alt=""></p>
<h1 align="center">FlowSwitch</h1>
<p align="center"><strong>Use multiple Codex accounts without signing in again. Finish this turn, then send the next request with your backup account.</strong></p>

![Demo showing five-hour and weekly quotas, a switch from Work to Backup, and the response status](assets/flowswitch-demo-original.gif)

<p align="center">
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/download/v0.2.36/FlowSwitch-v0.2.36-Windows-x64.zip"><strong>Download Windows x64</strong></a> ·
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/download/v0.2.36/FlowSwitch-v0.2.36-macOS-Universal.dmg"><strong>Download macOS Universal (preview)</strong></a><br>
  Windows v0.2.36 · macOS v0.2.36 ·
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/latest">Release notes</a> ·
  <a href="PRIVACY.en.md">Privacy &amp; recovery</a> ·
  <a href="README.md">简体中文</a>
</p>

**Login and usage diagnostics** · In Settings, enable logging before reproducing an issue. Open the log folder, export a copy, or clear local logs. Logging is off by default. Files cover today and the previous six local calendar days, with no row or daily size limit. Events include timestamps, pseudonymous account IDs, refresh results and HTTP status codes. No email addresses, credentials or conversation content are logged. Exported copies remain until you delete them.

<p align="center"><small>macOS 13.3+ · Apple silicon and Intel · Ad hoc signature, no Apple notarization</small></p>

**Automatic warm-up** is available on Windows and macOS. Expand the backup account and enable **自动预热**. While running, FlowSwitch sends a small request near the start of an eligible quota window. This can use quota and leaves the request target unchanged.

> **Before adding an account** — When FlowSwitch first detects a ChatGPT account, it changes the Codex configuration to enable local forwarding by default. **Automatic switching is off by default.** A new target may receive conversation history, code and tool output. Use a trusted personal computer and switch only between accounts allowed to share that data. [Review data handling and recovery](PRIVACY.en.md)

**Silent mode is off by default.** Fresh installations refresh quota every 60 seconds for both the current and standby accounts. Updates preserve your saved preference. Enable silent mode in Settings to refresh standby accounts every 10 minutes. The current account stays on a 60-second interval. After five idle minutes with no requests in flight, routine polling pauses. Forwarding, scheduled warm-ups and warm-up checks at known quota resets remain available. UI or tray interaction and new requests resume polling.

**Windows in-app updates** · Users of v0.2.25 and its r-series builds must download the ZIP once. Starting with v0.2.26, Settings checks GitHub for new releases at startup by default. You can turn checks off. In v0.2.32 automatic downloads default to on unless previously disabled. On full exit, a cached update checked this session is installed after signature and digest verification. It takes effect at the next launch. GitHub receives the network request, not your Codex account data.

**Codex image generation and editing (Windows v0.2.32)** · Fixes the local 404 error. Prompts and reference images go to Codex using the account selected for that request and may use its quota. Check the target account before sending. Local limits apply to the whole JSON body, including encoded images. Chat and compaction allow 512 MiB, image generation and editing allow 128 MiB. Large uploads stream in parallel without fixed connection or upload counts. Transfers wait for buffer space and new connections pause when system memory is low. Partial data may reach the service before an interruption or size error. Upstream limits still apply. General file uploads, arbitrary URL forwarding and third-party image gateways are not enabled.

**HTTP 429** · Requests for the same account and endpoint share a cooldown based on Retry-After (5 seconds if unavailable). During cooldown new requests receive a local 429 without replay. Diagnostics show the source and suggested delay.

**Scheduled warm-up** · Starts at the selected local time and repeats every 5 hours 10 minutes while running. Tries all accounts, including disabled ones, and continues after failures. For multiple legacy times, the next one starts the cycle. Missed times are skipped. Warm-up may consume quota.

**Performance diagnostics** · Open Performance Diagnostics from the bottom-right menu and turn recording on before sending a request. You can save a CSV snapshot locally. Diagnostics are off by default. The limit defaults to 200 (adjustable from 1 to 2000). You can clear records manually. Only timing, size and status records are kept in memory. Turning diagnostics off clears them. Upstream read timeout is 10 minutes. Separate image endpoints have a 15-minute total timeout.

**Windows v0.2.36** · Start FlowSwitch before Codex. With an eligible ChatGPT account, local forwarding starts by default. Closing the window minimizes to the tray by default. General settings let you quit on close or opt into launching at Windows sign-in for the current user. Traditional switching settings appear only with forwarding off. To use ordinary conversations independently, finish your tasks, quit Codex, exit FlowSwitch from the tray and reopen Codex. Dedicated conversations still require FlowSwitch. A helper attempts to restore settings after a crash. If both processes stop, power fails or settings conflict, check the configuration before sending messages. The manual steps below also apply to older versions.

## Get started

Install the Codex desktop app and verify your download using the SHA-256 values below.

- **Windows x64** requires Microsoft Edge WebView2 Runtime. Extract the ZIP and run `FlowSwitch.exe`.
- **macOS 13.3 or later** uses one DMG for Apple silicon and Intel Macs. Open the DMG, drag FlowSwitch into Applications and launch it from there. This preview is signed ad hoc and has not been notarized by Apple. macOS may block it from opening. To upgrade, finish active tasks and quit FlowSwitch with ⌘Q before replacing the app.

1. **Open FlowSwitch.** On a Mac, you can also click the menu bar icon and choose **打开 FlowSwitch** at the bottom of the panel.
2. **Add an account.** Select **添加账号** → **ChatGPT 登录** → **生成登录链接** and authorize in your browser. Repeat for other accounts.
3. **Restart Codex.** After initial setup, leave FlowSwitch running and fully quit and reopen Codex.
4. **Check forwarding.** Send a test message without sensitive content. Open the bottom-right panel in FlowSwitch to check **当前请求账号** (target account) and **转发状态** (forwarding status).

<details>
<summary>Verify the downloads</summary>

**Windows** — The executable is unsigned. In your download folder, run this PowerShell command.

```powershell
Get-FileHash -LiteralPath .\FlowSwitch-v0.2.36-Windows-x64.zip -Algorithm SHA256
```

Compare the hash with the value below, ignoring letter case. Do not run the program if they differ.

```text
0bd1ed503a23f80da5668be519bbd207b7e03240e7605a49f3905b642bbd81d3
```

**macOS** — In Terminal, run this in the download folder. Compare the output with the hash below. Do not open the DMG if they differ.

```sh
shasum -a 256 FlowSwitch-v0.2.36-macOS-Universal.dmg
```

```text
38463fbd79094ee7d9fda4e9746108bae9b83d030c9ccb17931a7ecb82e31efd
```

</details>

## Everyday use

| Task | Action |
| --- | --- |
| Check reset times | Compare the five-hour and seven-day columns. Hover over a quota bar for the exact reset time. |
| Windows system tray | Right-click the tray icon to open the [quota panel](assets/tray.png). Left-click to show or hide the main window. |
| macOS menu bar | Click for quotas, or right-click for Dock settings and Quit. With forwarding enabled, select a target in the quota panel or main window. The menu checkmark indicates the official login. |
| Switch manually | With forwarding enabled, wait for the current turn and tool calls to finish. Select **切换** next to an account. The next turn uses that target without another restart. |
| Switch automatically | Open the bottom-right [switching panel](assets/automatic.png), set the five-hour and seven-day thresholds and turn on **自动切换**. |

**The defaults are 10% for five hours and 5% for seven days.** Set each threshold to an integer from 1 to 100. A balance strictly below either threshold triggers a search for another account. Upgrading keeps your existing switch setting and five-hour threshold.

FlowSwitch checks quota periodically. It skips accounts known to be below the weekly threshold and chooses the eligible account with the most five-hour quota left. If weekly data is unavailable, only the five-hour rule applies. If no account qualifies, it keeps the current target. In-flight requests can still fail if quota runs out.

**Switch timing on Windows and macOS v0.2.36** · Enable 自动切换 and choose 切换时机. When quota triggers a switch and a replacement is available, the default 按轮次切换 keeps tool results and retries on the original account for the current turn. New turns use the new account. With 请求结束后切换, subsequent requests can use the new account once all concurrent requests in the same turn finish. Pre-switch compaction waits for all transfers in either mode. Account-specific image, file and context references may stop working after a switch.

## FAQ

**Why hasn't my Codex avatar changed?**

The target applies to new turns sent through local forwarding. Codex and your browser can stay signed in to the original account. Switching adds no quota. **已收到响应** means a response arrived and does not verify billing.

**Why does the panel still show 待验证 (pending)?**

Check that FlowSwitch is running, both apps use the same Codex configuration and you restarted Codex after setup. Send a test message and check the time and result under **更多设置与请求记录**.

**How do I update, uninstall or restore direct connections?**

Finish your work, quit all Codex clients sharing the configuration, then open the bottom-right panel → **更多设置与请求记录** → **停用本地转发** → **确认关闭**. Exit FlowSwitch last. Launching it again may restore default forwarding. [Full recovery instructions](PRIVACY.en.md)

## Community and feedback

Search for group **`1138568425`** in QQ or scan the code below with QQ to share FlowSwitch tips and discuss feature ideas.

<p align="center"><a href="assets/qq-group.jpg"><img src="assets/qq-group.jpg" width="280" alt="QR code for FlowSwitch QQ group 1138568425. Click for the full-size image."></a></p>

[Search issues](https://github.com/Eleven-zhiang/FlowSwitch/issues) · [Report a bug or request a feature](https://github.com/Eleven-zhiang/FlowSwitch/issues/new/choose) · [All releases](https://github.com/Eleven-zhiang/FlowSwitch/releases)

Issues are public. Use fictional examples and omit authorization links, account files, full configurations and logs.

FlowSwitch is an independent third-party tool with no affiliation with OpenAI. This repository distributes Windows and macOS binaries and documentation. GitHub's **Source code** archives do not contain the application's source. See [LICENSE](LICENSE) and the license files in your download.
