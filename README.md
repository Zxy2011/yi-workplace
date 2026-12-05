# yi-workplace

个人长期工作区（私有单体仓库）：把多 Agent 协作契约，和四条业务线的可维护代码放在同一个仓库里，用目录隔离，而不是一开始拆成多个互不相通的仓库。

当前 GitHub 账号为 [Zxy2011](https://github.com/Zxy2011)。本仓库用于长期维护，不存放密钥、患者资料或未批准的既有项目内容。

## 业务目录

| 目录 | 业务 | 说明 |
| --- | --- | --- |
| `harness/` | 多 Agent 调度与任务交接 | 席位契约、任务卡、凭证、轮次记录 |
| `research-bio/` | 科研及生信分析自动化 | 流水线与文档；不含任何患者可识别数据 |
| `invest-quant/` | 投资研判与量化交易回测 | 研究笔记与回测代码；默认只做模拟，不下真实订单 |
| `commerce/` | 跨境电商及数字产品 | 产品、刊登与运营材料 |
| `shared/` | 跨线共用 | 任务卡/凭证模板与结构说明 |
| `docs/` | 仓库级文档 | 架构、任务管理、安全规则 |

## 先读这些

1. [AGENTS.md](AGENTS.md) — 所有 Agent 和协作者的工作约定
2. [docs/architecture.md](docs/architecture.md) — 为什么用单体仓库、何时再拆仓
3. [docs/task-management.md](docs/task-management.md) — Issue / 任务卡 / PR / 凭证怎么转
4. [SECURITY.md](SECURITY.md) — 禁止入库的内容

## 工作方式（摘要）

- 用 GitHub Issues 做任务卡，用 Pull Request 合入 `main`，用 `harness/receipts/` 证明「做完」
- 席位分工：顾问定目标，侦察只读，构建者按一张卡实现，验证者独立核对并写凭证
- 聊天里的完成声称不算完成；没有凭证的检查项视为未完成
- 本仓库不上传 API Key、私钥、患者资料，也不在未批准时导入或覆盖其他已有项目

## 本地开发

克隆后不要把 `.env`、原始数据或回测大文件提交上来。需要密钥时复制 `.env.example` 为 `.env`，只在本机填写。
