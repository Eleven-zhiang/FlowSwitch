<p align="center"><img src="assets/flowswitch.png" width="72" alt=""></p>
<h1 align="center">FlowSwitch</h1>
<p align="center"><strong>几个 Codex 账号，不用来回登录。当前这轮做完，下一条请求换备用号。</strong></p>

![示例账号演示：对比 5 小时和 7 天余量，从工作账号切到备用账号，再核对转发状态](assets/flowswitch-demo-original.gif)

<p align="center">
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/download/v0.2.35/FlowSwitch-v0.2.35-Windows-x64.zip"><strong>下载 Windows x64</strong></a> ·
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/download/v0.2.35/FlowSwitch-v0.2.35-macOS-Universal.dmg"><strong>下载 macOS 通用试用版</strong></a><br>
  Windows v0.2.35 · macOS v0.2.35 ·
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/latest">发布说明</a> ·
  <a href="PRIVACY.md">隐私与恢复</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center"><small>macOS 13.3 及以上 · Apple 芯片和 Intel · 临时签名，未经 Apple 公证</small></p>

**自动预热**　Windows 和 macOS 均支持。展开备用账号，开启「自动预热」。FlowSwitch 运行时，会在符合条件的新额度周期开始时发送一条小请求，可能消耗额度。预热不会切换请求账号。

> **添加账号前请留意**　首次检测到 ChatGPT 账号时，FlowSwitch 默认修改 Codex 配置并启用本地转发。**自动切换默认关闭**。切换后，同一对话的历史、代码和工具结果可能发送给新账号。请只在可信的个人电脑上使用，并确认账号之间可以共享这些内容。[了解数据流向和停用步骤](PRIVACY.md)

**静默模式默认关闭。** 首次安装时，当前账号和备用账号每 60 秒刷新额度。升级会保留已保存的开关状态。在右下角「设置」开启静默模式后，备用账号改为每 10 分钟刷新，当前账号仍每 60 秒刷新。连续 5 分钟无操作或转发且没有在途请求时，暂停常规后台刷新，保留本地转发、定时自动预热与已知额度重置时的预热检查。界面、托盘操作或新转发请求会唤醒程序。

**Windows 程序内更新**　v0.2.25 和 r 系列用户请先手动下载一次 ZIP。从 v0.2.26 起，程序默认启动时向 GitHub 检查新版本，可在设置中关闭或手动检查。v0.2.32 默认自动下载更新，保留已关闭的偏好。完全退出时自动安装本次已检查且签名与摘要校验通过的缓存包，下次启动生效。检查更新会访问 GitHub，不发送 Codex 账号资料。

**Codex 内置生图与编辑（Windows v0.2.32）**　修复转发时的 404。提示词和参考图会通过本次请求使用的账号提交给 Codex，可能消耗该账号额度。请先核对请求目标。本地上限按完整 JSON 计算。对话和上下文压缩为 512 MiB，图片生成和编辑为 128 MiB。大请求支持并行流式转发，不再按连接数或大请求个数限流。缓冲不足时等待，系统内存过低时暂停接入。断流或超限前，部分数据可能已发送。上游另有限制。未开放通用文件上传、任意网址转发或第三方卡密服务。

**429 限流**　同一账号的同一接口共用等待期。优先按上游 Retry-After 等待，未提供有效时间时默认 5 秒。期间新请求在本地返回 429，不自动重发。诊断可查看来源和建议等待时间。

**定时自动预热**　首次按本地时间执行，随后每隔 5 小时 10 分钟依次尝试所有账号，包括已禁用账号。单个失败不影响后续账号。旧版多个时间取下一次为起点。请保持程序运行，错过不补跑。预热可能消耗额度。

**性能诊断**　从右下角菜单打开独立诊断页，开启记录后再发送请求。可手动导出 CSV，导出的文件由用户保管。默认关闭，默认保留最近 200 条，可设置 1 至 2000 条或手动清空。请求的耗时、体积与状态仅存于内存，关闭即清空。上游读取超时 10 分钟，独立图片接口总超时 15 分钟。

**Windows v0.2.35** · 先打开 FlowSwitch，再打开 Codex。检测到可用的 ChatGPT 账号后默认自动开启本地转发。默认关闭窗口会保留托盘运行，可在通用设置中改为退出。开机启动默认关闭，仅在用户开启时写入当前用户启动项。传统切换设置仅在停用本地转发后显示。想独立使用普通对话，请完成任务并关闭 Codex，从托盘退出 FlowSwitch，再打开 Codex。专用对话仍需转发。主程序异常结束时，独立进程会尝试恢复配置。断电、两个进程同时结束或配置冲突时，请先检查配置。下方的手动停用步骤也适用于旧版。

## 第一次使用

请先安装 Codex 桌面应用，按系统下载并核对下方 SHA-256。

- **Windows x64**　需要 Microsoft Edge WebView2 运行时。解压 ZIP，双击 `FlowSwitch.exe`。
- **macOS 13.3 及以上**　Apple 芯片和 Intel Mac 共用同一个 DMG。打开磁盘映像，将 FlowSwitch 拖到「应用程序」，再从那里启动。试用版采用临时签名，未经 Apple 公证，系统可能阻止首次启动。升级时请先完成当前任务，按 ⌘Q 完全退出 FlowSwitch，再用新版替换旧版。

1. **打开 FlowSwitch。** Mac 用户也可左键单击菜单栏图标，在面板底部选择「打开 FlowSwitch」。
2. **添加账号。** 点击「添加账号」→「ChatGPT 登录」→「生成登录链接」，在浏览器中完成授权。重复此步骤即可添加其他账号。
3. **重启 Codex。** 首次配置后，保持 FlowSwitch 运行，完整退出并重新打开 Codex。
4. **确认转发。** 在 Codex 里发一条不含敏感信息的测试消息。打开 FlowSwitch 右下角的切换面板，核对「当前请求账号」和「转发状态」。

<details>
<summary>如何校验下载文件？</summary>

**Windows**　程序尚未进行数字签名。在下载目录打开 PowerShell，运行以下命令。

```powershell
Get-FileHash -LiteralPath .\FlowSwitch-v0.2.35-Windows-x64.zip -Algorithm SHA256
```

将输出的 Hash 与下方值逐位比对，大小写不限。若不一致，请勿运行。

```text
0bd1ed503a23f80da5668be519bbd207b7e03240e7605a49f3905b642bbd81d3
```

**macOS**　在下载目录打开终端，运行以下命令并与下方值比对。若不一致，请勿打开 DMG。

```sh
shasum -a 256 FlowSwitch-v0.2.35-macOS-Universal.dmg
```

```text
38463fbd79094ee7d9fda4e9746108bae9b83d030c9ccb17931a7ecb82e31efd
```

</details>

## 日常使用

| 想做什么 | 怎么操作 |
| --- | --- |
| 查看多久后恢复额度 | 对比「5 小时剩余」和「7 天剩余」，将鼠标悬停在进度条上查看重置时间。 |
| Windows 托盘 | 右键点击托盘图标打开[额度面板](assets/tray.png)，左键打开或收起主窗口。 |
| macOS 菜单栏 | 左键查看额度，右键设置 Dock 图标或退出。开启转发后，请在额度面板或主窗口切换目标。右键菜单中的勾表示官方登录账号。 |
| 手动切换账号 | 启用转发后，等当前任务和工具调用完成，再点目标账号旁的「切换」。下一轮生效，无需再次重启。 |
| 低额度时自动切换 | 在右下角打开[切换面板](assets/automatic.png)，分别设置 5 小时和 7 天剩余额度阈值，开启「自动切换」。 |

**默认阈值为 5 小时 10%、7 天 5%**，两项都可设为 1% 至 100% 的整数。任一窗口的余量低于对应阈值就尝试切换，等于阈值时不触发。例如 5 小时还剩 57%、7 天只剩 4% 时也会尝试换号。升级保留原开关和 5 小时阈值。

FlowSwitch 会定期检查额度，跳过已知周余量低于阈值的账号，缺少周数据时沿用 5 小时规则，优先选择 5 小时余量最多的达标账号。如果没有合适账号，就保留原目标。已发出的请求仍可能因额度耗尽而中断。

**Windows 和 macOS v0.2.35 的切换时机**　开启「自动切换」后，在「切换时机」中选择。触发额度条件并找到可用账号后，默认的「按轮次切换」会让当前轮次的工具回传和重试继续使用原账号，新轮次使用新账号。选「请求结束后切换」时，同一轮的并行请求全部结束后，后续请求就可以使用新账号。开启「切换前压缩」时，两种模式都等待所有传输结束。跨账号后，原账号的图片、文件或上下文引用可能失效。

## 常见问题

**为什么 Codex 头像没变？**

「请求目标」只决定经本地转发的下一轮请求使用哪个账号。Codex 官方登录和浏览器登录可以保持不变。切换不会增加额度，「已收到响应」也无法证明实际扣费归属。

**为什么一直显示「待验证」？**

确认 FlowSwitch 正在运行、两个程序使用同一份 Codex 配置，并且首次配置后已完整重启 Codex。发一条测试消息后，在「更多设置与请求记录」中核对时间和结果。

**如何升级、卸载或恢复直连？**

先完成任务并退出共用配置的 Codex 客户端，再打开右下角切换面板 →「更多设置与请求记录」→「停用本地转发」→「确认关闭」。最后退出 FlowSwitch。下次启动 FlowSwitch 时可能重新启用默认转发。[查看完整恢复步骤](PRIVACY.md)

## 交流与反馈

在 QQ 搜索群号 **`1138568425`**，或用 QQ 扫描下方二维码，加入 FlowSwitch 用户交流群，分享使用技巧、讨论功能建议。

<p align="center"><a href="assets/qq-group.jpg"><img src="assets/qq-group.jpg" width="280" alt="FlowSwitch QQ 交流群二维码，群号 1138568425，点击查看原图"></a></p>

[查看已有问题](https://github.com/Eleven-zhiang/FlowSwitch/issues) · [报告故障或建议功能](https://github.com/Eleven-zhiang/FlowSwitch/issues/new/choose) · [历史版本](https://github.com/Eleven-zhiang/FlowSwitch/releases)

反馈是公开的。请用示例账号描述问题，不要上传授权链接、账号文件、完整配置或日志。

FlowSwitch 是独立的第三方工具，与 OpenAI 无隶属关系。本仓库提供 Windows 和 macOS 成品及使用文档。请从上方下载 ZIP 或 DMG，GitHub 自动生成的 **Source code** 压缩包不含程序源码。第三方声明见 [LICENSE](LICENSE) 和下载包内的许可文件。
