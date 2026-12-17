# dsh-session-stats-panel

简体中文 · [English](README.en.md)

> [!WARNING]
> **已停止维护（2026-12-14）。** 不建议新安装，不再适配新版 DeepSeek Harness。内置价格表停留在 2026-09-18 的快照。面板金额是历史口径下的估算，实际费用以服务商账单为准。

DeepSeek Harness 的 Web 插件，在右侧显示当前会话的用量和运行统计；DeepSeek 账户余额另行读取，不是会话余额。

## 面板显示什么

| 指标 | 计算方式 |
| --- | --- |
| 缓存命中率 | 缓存读 token ÷ 总计费输入 token（未命中输入、缓存读、缓存写） |
| 累计 token | 未命中输入、缓存读、缓存写和输出之和 |
| 模型请求与耗时 | 模型请求步骤数，以及累计模型与工具执行耗时（不是会话经过时长） |
| 会话费用 | 仅对 DeepSeek 模型显示，按内置历史价格表估算 |
| DeepSeek 账户余额 | 浏览器每两分钟向 Harness 后端查询；由后端读取凭据并调用 DeepSeek，API key 不返回浏览器 |

## 如何解读费用

面板用**查看时刻**（北京时间）的峰谷档和会话当前模型，为整场会话的累计 token 估价。它不会逐次按请求时间或模型计算。会话跨越峰谷时段、切换过模型，或使用冻结价表未明确覆盖的模型时，估算可能与账单有较大差异。余额查询不可用时显示 `—`，不表示余额为零。

历史环境要求：Node.js 20+，使用支持该插件接口的 Harness Web 环境；未验证新版兼容性。

## 项目资料

- [更新日志](CHANGELOG.md) · [历史安装说明](https://github.com/a1113622001/dsh-session-stats-panel/blob/ff9612fdbc5af878c32d19461d1b4cd7d5f58b84/README.en.md)
- [面板与估算逻辑](lib/client.js) · [余额路由](lib/index.js) · [历史价格实现](lib/pricing.js)
- [MIT 许可证](LICENSE)
