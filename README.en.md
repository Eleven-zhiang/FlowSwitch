<p align="center"><img src="assets/flowswitch.png" width="72" alt=""></p>
<h1 align="center">FlowSwitch</h1>
<p align="center"><strong>Compare Codex quotas on Windows and choose which account handles your next turn.</strong></p>
<p align="center">
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/download/v0.2.25/FlowSwitch-v0.2.25-Windows-x64.zip"><strong>Download Windows x64 · v0.2.25</strong></a><br>
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/latest">Release notes</a> ·
  <a href="PRIVACY.en.md">Privacy &amp; recovery</a> ·
  <a href="README.md">简体中文</a>
</p>

![Demo showing five-hour and weekly quotas, a switch from Work to Backup, and the response status](assets/switch.gif)

In this demo, Work has **18%** of its five-hour quota left. Select **切换** next to Backup, then check the target and response status after the next turn. All accounts and values shown are simulated.

> **Before adding an account** — When FlowSwitch first detects a ChatGPT account, it changes the Codex configuration to enable local forwarding by default. **Automatic switching is off by default.** A new target may receive conversation history, code and tool output. Use a trusted personal computer and switch only between accounts allowed to share that data. [Review data handling and recovery](PRIVACY.en.md)

## Get started

1. **Download and extract.** You'll need the Codex desktop app and Microsoft Edge WebView2 Runtime. Verify the ZIP before extracting it, then run `FlowSwitch.exe`.
2. **Add an account.** Select **添加账号** → **ChatGPT 登录** → **生成登录链接** and authorize in your browser. Repeat for other accounts.
3. **Restart Codex.** After initial setup, leave FlowSwitch running and fully quit and reopen Codex.
4. **Check forwarding.** Send a test message without sensitive content. Open the bottom-right panel in FlowSwitch to check **当前请求账号** (target account) and **转发状态** (forwarding status).

<details>
<summary>Verify the v0.2.25 download</summary>

The Windows executable is unsigned. In your download folder, run this PowerShell command.

```powershell
Get-FileHash -LiteralPath .\FlowSwitch-v0.2.25-Windows-x64.zip -Algorithm SHA256
```

Compare the hash with the value below, ignoring letter case. Do not run the program if they differ.

```text
d1c89c0edbe2e23cc9126d717bd0153cd45882670a411abfd8c4f7ba8550b7b1
```

</details>

## Everyday use

| Task | Action |
| --- | --- |
| Check reset times | Compare the five-hour and seven-day columns. Hover over a quota bar for the exact reset time. |
| View quotas in the tray | Right-click the tray icon to open the [quota panel](assets/tray.png). Left-click to show or hide the main window. |
| Switch manually | With forwarding enabled, wait for the current turn and tool calls to finish. Select **切换** next to an account. The next turn uses that target without another restart. |
| Switch automatically | Open the bottom-right [switching panel](assets/automatic.png), set a five-hour threshold and turn on **自动切换**. |

With a **10% threshold**, exactly 10% remaining won't trigger a switch while weekly quota remains. Below 10%, FlowSwitch looks for another account. Exhausting the weekly quota also triggers a check, even with 47% left in the five-hour window.

While enabled, FlowSwitch checks once a minute. It skips accounts with exhausted weekly quotas and selects the eligible account with the most five-hour quota left. It pauses switching during transfers and keeps the current target if no account qualifies.

## FAQ

**Why hasn't my Codex avatar changed?**

The target applies to new turns sent through local forwarding. Codex and your browser can stay signed in to the original account. Switching adds no quota. **已收到响应** means a response arrived and does not verify billing.

**Why does the panel still show 待验证 (pending)?**

Check that FlowSwitch is running, both apps use the same Codex configuration and you restarted Codex after setup. Send a test message and check the time and result under **更多设置与请求记录**.

**How do I update, uninstall or restore direct connections?**

Finish your work, quit all Codex clients sharing the configuration, then open the bottom-right panel → **更多设置与请求记录** → **停用本地转发** → **确认关闭**. Exit FlowSwitch last. Launching it again may restore default forwarding. [Full recovery instructions](PRIVACY.en.md)

## Feedback and releases

[Search issues](https://github.com/Eleven-zhiang/FlowSwitch/issues) · [Report a bug or request a feature](https://github.com/Eleven-zhiang/FlowSwitch/issues/new/choose) · [All releases](https://github.com/Eleven-zhiang/FlowSwitch/releases)

Issues are public. Use fictional examples and omit authorization links, account files, full configurations and logs.

FlowSwitch is an independent third-party tool with no affiliation with OpenAI. This repository distributes Windows binaries and documentation. GitHub's **Source code** archives do not contain the application's source. See [LICENSE](LICENSE) and the notices in the ZIP.
