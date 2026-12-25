# Privacy, forwarding and recovery

[Back to FlowSwitch](README.en.md) · [简体中文](PRIVACY.md) · v0.2.36 · Windows x64 and macOS Universal preview

**Switch only between accounts allowed to process the same conversation.** If a work project cannot be shared with a personal account, keep those accounts separate. When in doubt, leave automatic switching off and avoid switching accounts within a conversation.

**Windows in-app updates** · Users of v0.2.25 and its r-series builds must download the ZIP once. Starting with v0.2.26, Settings checks GitHub for new releases at startup by default. You can turn checks off. In v0.2.32 automatic downloads default to on unless previously disabled. On full exit, a cached update checked this session is installed after signature and digest verification. It takes effect at the next launch. GitHub receives the network request, not your Codex account data.

**Codex image generation and editing (Windows v0.2.32)** · Fixes the local 404 error. Prompts and reference images go to Codex using the account selected for that request and may use its quota. Check the target account before sending. Local limits apply to the whole JSON body, including encoded images. Chat and compaction allow 512 MiB, image generation and editing allow 128 MiB. Large uploads stream in parallel without fixed connection or upload counts. Transfers wait for buffer space and new connections pause when system memory is low. Partial data may reach the service before an interruption or size error. Upstream limits still apply. General file uploads, arbitrary URL forwarding and third-party image gateways are not enabled.

**Login and usage diagnostics** · In Settings, enable logging before reproducing an issue. Open the log folder, export a copy, or clear local logs. Logging is off by default. Files cover today and the previous six local calendar days, with no row or daily size limit. Events include timestamps, pseudonymous account IDs, refresh results and HTTP status codes. No email addresses, credentials or conversation content are logged. Exported copies remain until you delete them.

**Performance diagnostics** · Open Performance Diagnostics from the bottom-right menu and turn recording on before sending a request. You can save a CSV snapshot locally. Diagnostics are off by default. The limit defaults to 200 (adjustable from 1 to 2000). You can clear records manually. Only timing, size and status records are kept in memory. Turning diagnostics off clears them. Upstream read timeout is 10 minutes. Separate image endpoints have a 15-minute total timeout.

**Windows v0.2.32** · Start FlowSwitch before Codex. With an eligible ChatGPT account, local forwarding starts by default. Closing the window minimizes to the tray by default. General settings let you quit on close or opt into launching at Windows sign-in for the current user. Traditional switching settings appear only with forwarding off. To use ordinary conversations independently, finish your tasks, quit Codex, exit FlowSwitch from the tray and reopen Codex. Dedicated conversations still require FlowSwitch. A helper attempts to restore settings after a crash. If both processes stop, power fails or settings conflict, check the configuration before sending messages. The manual steps below also apply to older versions.

## What leaves the computer?

- **Sign-in and quotas.** Browser authorization, session renewal and quota checks contact OpenAI or ChatGPT services. Checking quotas requires a network connection.
- **Forwarding.** When FlowSwitch first detects a ChatGPT account, it configures local forwarding by default. Other Codex clients and projects sharing that configuration can also be affected. Requests reach FlowSwitch via HTTP on the local loopback interface. FlowSwitch then sends them to the ChatGPT Codex service using the selected account.
- **Changing the target.** With request-based switching, the account can change within a turn. Subsequent requests can include history, code, file contents and tool output. The target applies to conversations using this forwarding service, potentially across multiple windows. Cloud tasks and other services may use a different account.

Use a trusted, single-user computer. With forwarding enabled, start FlowSwitch and check that it is listening before opening Codex. If FlowSwitch stops unexpectedly or reports a port conflict, **stop sending messages and quit Codex**. Another local process occupying that port could receive requests and authentication data.

## Local files

On macOS, the corresponding files are `~/.codex-switcher/accounts.json`, `~/.codex-switcher/settings.json` and `~/.codex/config.toml`.

| Default Windows path | Contents |
| --- | --- |
| `%USERPROFILE%\.codex-switcher\accounts.json` | Accounts and authorization credentials. Anyone with read access may obtain sign-in information. |
| `%USERPROFILE%\.codex-switcher\settings.json` | Desktop preferences. |
| `%USERPROFILE%\.codex\config.toml` | Codex settings. FlowSwitch adds managed forwarding settings and backs up a nonempty file as `config.switcher-*.bak` in the same directory. |

If you use a custom Codex home, check that directory instead. Account exports can contain credentials. Never post authorization links, exports, configuration, forwarding URLs, state files, backups or full logs. Use fictional examples and redact email addresses, identifiers and project content from screenshots.

## Restore direct connections, update or uninstall

1. Finish active tasks and tool calls. Quit all Codex clients sharing the configuration. Leave FlowSwitch running.
2. Open the bottom-right [switching panel](assets/automatic.png) → **更多设置与请求记录** → **停用本地转发** → **确认关闭**. This also turns off automatic switching. Turning off **自动切换** alone leaves forwarding enabled.
3. Confirm forwarding is disabled. To remove a saved account, expand its actions and select **移除账号**. Switch away from the current target or disable forwarding before removing it. Removal does not revoke server-side authorization or erase exported copies.
4. Exit FlowSwitch. On macOS, closing the window can leave forwarding active. After disabling forwarding, press ⌘Q to quit. You can now replace or remove the program files. To connect directly, reopen Codex without starting FlowSwitch. Launching FlowSwitch again with a saved account may re-enable default forwarding.

Conversations that relied on dedicated routing may no longer work. If disabling fails because of a configuration conflict, save a copy of the current file, compare it with the earlier backup and preserve any later changes. Do not overwrite `auth.json` or delete the entire Codex directory.
