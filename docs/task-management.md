# 任务管理规则

## 三级对象

| 对象 | 放在哪里 | 作用 |
| --- | --- | --- |
| 目标 GOAL | GitHub Issue（类型：目标）或 `harness/` 下的 GOAL 文件 | 一条条可独立核对的检查项，作为终点线 |
| 任务卡 | GitHub Issue（类型：任务卡），需要时可在 `harness/cards/` 留一份副本 | 一次只做一件事，有完成定义和席位 |
| 凭证 | `harness/receipts/`，并在对应 Issue 中链接 | 证明某条检查项通过；只能由验证者写 |

没有凭证的检查项 = 未完成。聊天里说「做完了」不算。

## Issue 标签

创建仓库后请加上这些标签（也可按 `docs/labels.md` 一次性建好）：

- 业务：`domain:harness` `domain:bio` `domain:quant` `domain:commerce`
- 席位：`seat:advisor` `seat:scout` `seat:builder` `seat:verifier`
- 状态：`status:ready` `status:in-progress` `status:review` `status:blocked` `status:done`
- 类型：`type:goal` `type:card` `type:bug`

## 流转

1. 顾问开「目标」Issue，列出检查项 G1、G2…
2. 顾问再开一张或多张「任务卡」Issue，每张只指向部分检查项，并指定建议席位
3. 执行席位把状态改为 `status:in-progress`，在分支上工作
4. 完成后开 PR，任务卡改为 `status:review`，在卡上写明变更路径和复现命令
5. 验证者按目标、任务卡、diff、复现命令核对；通过则添加凭证文件并链接到 Issue
6. 合并 PR；目标 Issue 里勾选已有凭证的检查项
7. 若连续多轮仍不能关闭目标，停下来交给人类，不要无限改下去（建议上限 6 轮）

## PR 规则

- 基分支为 `main`
- 标题带业务线，例如 `quant: 补回测逐笔表字段`
- 一个 PR 对应一张任务卡；不要夹带无关重构
- 描述里写：关闭哪张卡、如何复现、改了哪些路径、未做哪些事
- 验证者通过之前不要合并

## 轮次

大型目标在 `harness/rounds/` 留下每一轮计划、侦察报告和验证报告，便于以后审计，而不把过程写进聊天。
