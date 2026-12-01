---
name: project-agent-workflow
description: Initialize or update a repository's Agent collaboration workflow by adapting AGENTS.md, agent-context guides, and a shared plan for feature planning, implementation, and acceptance. Use for setting up or revising this workflow, or when explicitly asked to continue a feature from its plan.
---

# 项目 Agent 协作流程

把项目规则、项目知识和单项功能的计划分别存放。根目录 `AGENTS.md` 定义协作规则和阅读入口，`agent-context/` 存放按需查阅的指南和项目历史，功能计划记录本次改动的决策和验证证据。

## 选择操作

- 用户要求初始化、补齐或升级目标仓库的流程时，读 [初始化与升级](references/initialization.md)，用 `assets/project/` 里的模板，按照目标项目实际情况生成文档。初始化时先确认用户是否启用代码注释规则，有该项目的明确选择时沿用。
- 用户要求规划、实施或验收具体任务时，先读目标项目已有的规则和相关指南。按项目已采用的流程操作，沿用用户指定的计划；具体任务无须附带初始化或升级。仓库尚无这套流程时，可在用户要求的范围内参考[计划模板](assets/project/agent-context/plan-template.md)。

## 计划如何接力

- 新功能、跨模块或高风险变更使用一项功能一份计划。低风险小修复可直接处理并核对。用改动范围、接口、持久化、权限和全局行为判断风险。
- 规划时记录范围、已核实的代码入口、关键决定、实施步骤、验收条件和验证方式。项目无明确约定时使用 `docs/plans/<任务名>.md`，作为可纳入 Git 的项目文档。计划模式只能输出时，在聊天给出完整计划，按用户后续要求写入文件。
- 改动涉及存量数据、公共接口或线上状态时，在计划中确认新旧版本的兼容范围、停止或回退条件、恢复方式及验证。标出不可逆步骤和执行前需确认的前提。
- 功能有成熟实现可复用，或涉及第三方依赖、集成、新界面和重要 UI 改版时，按项目的规划指南开展选型或设计。项目缺少对应指南时，参考[方案选型与 UI 设计](assets/project/agent-context/planning.md)，规划阶段把选择和理由写入同一份计划。
- 每次起草或实质修订详细计划后，交付、保存定稿或实施前，按[方案简化审查](assets/project/agent-context/planning.md#方案简化审查)使用 Ponytail 审查并修订同一份计划。只读计划模式也执行这一步。
- 开始写代码前查找项目内可复用的实现，新增类、方法或字段前按[开发指南](assets/project/agent-context/development.md#实施前核对)自行判断必要性。发现计划之外的新增结构时同样检查。
- 实施和验收读取同一路径。未指定时找唯一匹配的计划；接力时找不到或有多份匹配，向用户确认计划名或路径。计划前提有变化时，定点核对并更新原计划。修改使既有实施状态或测试证据失效时，取消相应勾选。
- 任务暂停、阻塞或交接时，在原计划记下已完成步骤、下一步、待决事项和最后有效的验证证据。接手先核对实际改动和计划进度。跨工作树时事先确认双方可访问的同一份计划及执行所在工作树。
- 完成实施和静态核对才勾「已执行」。最终改动通过计划要求的全部测试才勾「已验证测试」。没有适用测试、未执行、未跑完或失败时保持未勾选，并记原因。按目标项目约定和本次用户授权安排验证。验收时分别记录设计检查和测试证据。
- 查找先前决策和交付证据时，先读项目历史中的相关条目，再追溯证据。交付时给出计划路径和实际进展。重要交付、关键方案变更或验收状态更新按[项目历史](assets/project/agent-context/project-history.md)的方式记到目标项目的现有历史文件。稳定的模块入口、行为和修改约束可补进功能说明。
