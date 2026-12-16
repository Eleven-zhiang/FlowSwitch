# FlowSwitch

**在一个窗口里查看 Codex 额度，选择下一轮对话使用的账号。**

FlowSwitch 是面向 Windows 的多账号桌面工具，提供简体中文界面、列表和卡片视图，以及可直接操作的托盘面板。

## 下载与运行

1. 在 [Releases](https://github.com/Eleven-zhiang/FlowSwitch/releases/latest) 下载 `FlowSwitch-v0.2.25-Windows-x64.zip`，解压到独立目录。
2. 确认已安装 Microsoft Edge WebView2 运行时，双击 `FlowSwitch.exe`。
3. 添加账号后即可查看额度。程序未进行数字签名，请核对下方 SHA-256 后再运行。

```powershell
Get-FileHash -LiteralPath .\FlowSwitch-v0.2.25-Windows-x64.zip -Algorithm SHA256
```

```text
d1c89c0edbe2e23cc9126d717bd0153cd45882670a411abfd8c4f7ba8550b7b1
```

## 使用技巧

| 操作 | 效果 |
| --- | --- |
| 左键单击托盘图标 | 打开或收起主窗口 |
| 右键单击托盘图标 | 查看额度、重置时间和当前目标 |
| 点击可用账号的「切换」 | 切换后续新轮次的请求目标 |
| 设置自动切换阈值 | 根据 5 小时和 7 天剩余额度选择可用账号 |

展开账号可刷新额度、查看用量统计和点数。账号名称下方会显示可获取的订阅到期日。

## 转发与隐私

无感切换通过本地转发处理请求。共用配置的其他客户端也可能受影响。首次更改转发配置后请完整重启 Codex，并保持 FlowSwitch 运行。请求进行中请等待本轮结束再切换。

同一对话中的历史、代码和工具结果可能发送给新目标账号。请仅在允许共享数据的账号之间切换。退出或升级前请先完成当前任务。不要在公开反馈中粘贴账号数据、令牌或完整配置。

## 关于本仓库

本仓库用于分发 Windows 桌面版本与使用说明。GitHub 自动生成的仓库快照仅包含公开文档和许可。程序随附第三方许可说明，相关版权声明见 [LICENSE](LICENSE)。

FlowSwitch 是独立开发维护的第三方工具，与 OpenAI 无隶属关系。
