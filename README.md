<p align="center"><img src="assets/flowswitch.png" width="72" alt=""></p>
<h1 align="center">FlowSwitch</h1>
<p align="center"><strong>查看 Codex 余量，选择下一轮的账号</strong></p>
<p align="center">
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/download/v0.2.25/FlowSwitch-v0.2.25-Windows-x64.zip"><strong>下载 Windows x64 版 · v0.2.25</strong></a><br>
  <a href="https://github.com/Eleven-zhiang/FlowSwitch/releases/latest">发布说明</a> ·
  <a href="PRIVACY.md">隐私与恢复</a> ·
  <a href="README.en.md">English</a>
</p>

![示例账号演示：对比 5 小时和 7 天余量，从工作账号切到备用账号，再核对转发状态](assets/switch.gif)

图中为模拟数据。工作账号的 5 小时额度还剩 **18%**，点击「切换」选用备用账号，下一轮收到响应后在右下角核对结果。

> **添加账号前请留意**　首次检测到 ChatGPT 账号时，FlowSwitch 默认修改 Codex 配置并启用本地转发。**自动切换默认关闭**。切换后，同一对话的历史、代码和工具结果可能发送给新账号。请只在可信的个人电脑上使用，并确认账号之间可以共享这些内容。[了解数据流向和停用步骤](PRIVACY.md)

## 第一次使用

1. **下载并解压。** 准备好 Codex 桌面应用和 Microsoft Edge WebView2 运行时。下载上方 ZIP，核对校验值后解压，运行 `FlowSwitch.exe`。
2. **添加账号。** 点击「添加账号」→「ChatGPT 登录」→「生成登录链接」，在浏览器中完成授权。重复此步骤即可添加其他账号。
3. **重启 Codex。** 首次配置后，保持 FlowSwitch 运行，完整退出并重新打开 Codex。
4. **确认转发。** 在 Codex 里发一条不含敏感信息的测试消息。打开 FlowSwitch 右下角的切换面板，核对「当前请求账号」和「转发状态」。

<details>
<summary>如何校验 v0.2.25 的下载文件？</summary>

Windows 版尚未进行数字签名。在下载目录打开 PowerShell，运行以下命令。

```powershell
Get-FileHash -LiteralPath .\FlowSwitch-v0.2.25-Windows-x64.zip -Algorithm SHA256
```

将输出的 Hash 与下方值逐位比对，大小写不限。若不一致，请勿运行。

```text
d1c89c0edbe2e23cc9126d717bd0153cd45882670a411abfd8c4f7ba8550b7b1
```

</details>

## 日常使用

| 想做什么 | 怎么操作 |
| --- | --- |
| 查看多久后恢复额度 | 对比「5 小时剩余」和「7 天剩余」，将鼠标悬停在进度条上查看重置时间。 |
| 在托盘快速查看 | 右键点击托盘图标打开[额度面板](assets/tray.png)，左键打开或收起主窗口。 |
| 手动切换账号 | 启用转发后，等当前任务和工具调用完成，再点目标账号旁的「切换」。下一轮生效，无需再次重启。 |
| 低额度时自动切换 | 在右下角打开[切换面板](assets/automatic.png)，设置 5 小时余量阈值，开启「自动切换」。 |

**以 10% 阈值为例**，5 小时余量正好是 10% 且周额度还有剩余时，继续使用当前账号。低于 10%，或 7 天额度耗尽时，程序会尝试切换。即使 5 小时还剩 47%，周额度耗尽也会触发检查。

开启后每分钟检查一次。程序跳过周额度已耗尽的账号，在达标账号中优先选择 5 小时余量最多的一个。请求传输中暂停切换，没有合适的账号时保持原目标。

## 常见问题

**为什么 Codex 头像没变？**

「请求目标」只决定经本地转发的下一轮请求使用哪个账号。Codex 官方登录和浏览器登录可以保持不变。切换不会增加额度，「已收到响应」也无法证明实际扣费归属。

**为什么一直显示「待验证」？**

确认 FlowSwitch 正在运行、两个程序使用同一份 Codex 配置，并且首次配置后已完整重启 Codex。发一条测试消息后，在「更多设置与请求记录」中核对时间和结果。

**如何升级、卸载或恢复直连？**

先完成任务并退出共用配置的 Codex 客户端，再打开右下角切换面板 →「更多设置与请求记录」→「停用本地转发」→「确认关闭」。最后退出 FlowSwitch。下次启动 FlowSwitch 时可能重新启用默认转发。[查看完整恢复步骤](PRIVACY.md)

## 反馈与版本

[查看已有问题](https://github.com/Eleven-zhiang/FlowSwitch/issues) · [报告故障或建议功能](https://github.com/Eleven-zhiang/FlowSwitch/issues/new/choose) · [历史版本](https://github.com/Eleven-zhiang/FlowSwitch/releases)

反馈是公开的。请用示例账号描述问题，不要上传授权链接、账号文件、完整配置或日志。

FlowSwitch 是独立的第三方工具，与 OpenAI 无隶属关系。本仓库提供 Windows 成品和使用文档，GitHub 的 **Source code** 压缩包不含程序源码。第三方声明见 [LICENSE](LICENSE) 和下载包内的许可文件。
