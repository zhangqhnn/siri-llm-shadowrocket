# Siri-LLM for Shadowrocket

Shadowrocket distribution based on of [Siri-LLM v1.7.0, upstream commit a4e7673](https://github.com/SirilLM/siri-llm/tree/a4e7673438c1e3d085c6305bd7bf123e621667e5). The module points to fixed commits of this repository, not a branch. See SHA256SUMS.txt for the script hashes. No API keys or user settings are included.

Original project by baby and contributors, MIT license. Bundled NSNanoCat util licensing is in NSNanoCat-util.txt and NOTICE.

## 1.7.1 · 绘图诊断

[模块订阅](https://raw.githubusercontent.com/zhangqhnn/siri-llm-shadowrocket/main/Siri.LLM.shadowrocket.sgmodule) · 在 Shadowrocket 的「配置 → 模块」更新。若旧地址固定到历史提交，停用旧模块后添加此地址。重新打开面板。

面板绘图测试等待上限为 180 秒，面板脚本配置为 200 秒。实际连接仍可能提前断开。Siri 对话的等待设置不变。

面板连接失败时会尝试读取本次绘图的最后阶段，不会自动重新提交绘图。新增诊断仅在本地保留最近一次的请求标识与阶段摘要（耗时、可用的 HTTP 状态和图片字节数）。若看到“准备回传”，说明脚本已完成图片检查和编码。若只看到“等待绘图服务”，还不能确定上游是否已完成请求。
