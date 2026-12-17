# dsh-session-stats-panel

[简体中文](README.md) · English

> [!WARNING]
> **Unmaintained since December 14, 2026.** New installs are not recommended, and compatibility with newer DeepSeek Harness releases is not maintained. The built-in price table is frozen at the September 18, 2026 snapshot. Panel figures are estimates; use your provider's bill for actual charges.

A DeepSeek Harness Web plugin that shows usage and runtime statistics for the current session in a right-side panel. The DeepSeek account balance is fetched separately and is not a session balance.

## What the panel shows

| Metric | How it is calculated |
| --- | --- |
| Cache hit rate | Cache-read tokens divided by total billed input (uncached input, cache reads and cache writes) |
| Total tokens | Uncached input, cache reads, cache writes and output |
| Model requests and runtime | Model request steps and accumulated model plus tool execution time, not elapsed session time |
| Session cost | An estimate for DeepSeek models using the frozen price table |
| DeepSeek account balance | The browser polls the Harness host every two minutes. The host reads the credential and calls DeepSeek; the API key is not returned to the browser. |

## How to interpret the estimate

The panel applies the Beijing-time peak or off-peak rate **when you view the session**, using the current session model for all accumulated tokens. It does not price requests separately by their timestamp or model. Sessions that span a rate change, switch models, or use models not explicitly covered by the frozen table may differ substantially from the actual bill. A balance shown as `—` is unavailable, not zero.

Historical requirements: Node.js 20 or later and a Harness Web version that supports the plugin interfaces. Compatibility with newer versions has not been verified.

## Project references

- [Changelog](CHANGELOG.md) · [Historical installation instructions](https://github.com/a1113622001/dsh-session-stats-panel/blob/ff9612fdbc5af878c32d19461d1b4cd7d5f58b84/README.en.md)
- [Panel and estimates](lib/client.js) · [Balance route](lib/index.js) · [Frozen pricing implementation](lib/pricing.js)
- [MIT license](LICENSE)
