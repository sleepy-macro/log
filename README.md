# sleepymacro 公开交易日志、笔记与周刊（`sleepy-macro/log`）

> 本仓库是 [sleepymacro.com](https://sleepymacro.com) 的唯一公开内容真源与透明账本，记录一个 `$10,000` 起始的**纯虚拟模拟实验（Paper Trading）**。
> **声明**：不荐股、不带单、不募资、不收费。

## 目录结构

| 路径 | 内容 |
|---|---|
| [`ledger/trades.jsonl`](ledger/trades.jsonl) & [`ledger/portfolio.json`](ledger/portfolio.json) | 唯一交割单账本（含哈希链与 Arbitrum EAS 交易哈希）及最新组合状态快照 |
| [`trades/`](trades/) | 每笔交易按「推导链 / 认错与离场」记录的公开日志 |
| [`issues/`](issues/) | 每周发布的周刊（个人手记 + 五格相关度跨市场扫表与前瞻 + 冻结的当期持仓快照） |
| [`notes/`](notes/) | 公开纯文字研究笔记 |
| [`assets/`](assets/) | 公开文章与交易日志使用的标准配图（相对路径引用，网页/邮件/GitHub 三端共用） |

## 怎么核对链上交易存档

1. **链上机制（Arbitrum One · `chainId: 42161`）**：
   - 链上仅存不可篡改的**纯交易交割单**（买入/卖出时间、品种、数量、价格与资金变动）。每笔单据计算 SHA-256 指纹后，通过官方 EAS 合约 `0xbD75f629A22Dc1ceD33dDA0b68c546A1c035c458` 调用 `timestamp(bytes32)` 盖戳。
   - 交易笔记、研究笔记与周刊正文纯走 Git 留痕，不和链上格式绑死。
2. **网页端一键校验**：
   - 在网站总览页展开任意一笔交易，点击 **“本地校验 SHA-256”**，浏览器会直接对交割单原文重算指纹并与记录哈希比对；点击 **“Arbiscan 原件 ↗”** 可查链上交易 Input Data（末尾 32 字节即同一串指纹）。
