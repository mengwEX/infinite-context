# Harness adapters / 宿主适配

Infinite Context is the project name, independent of the harness. The goal is for an agent to decide when to compact finished work, what to carry forward, and what to leave in the original session record.

| Harness | Status | Install |
| --- | --- | --- |
| DeepSeek Harness (DSH) | First adapter; offline checks target 0.2.2-rc.1 | [Install from source](../README.md#install-deepseek-harness) |
| Codex | Planned; host integration points still need evaluation | Not available |
| Other harnesses with programmatic tool calling (PTC) | Planned, one adapter at a time | Not available |

The current bundle is DSH-specific. For future adapters, keep block membership, replacement planning, and agent-facing retention rules independent of the host. Each adapter owns programmatic tool registration, turn boundaries, prompt replacement, and session persistence. PTC alone is insufficient: a harness also needs a supported way to replace the model's active context while preserving the original record. Verify those extension points, replay after restart, and in-flight tool handling before claiming support.

项目与宿主解耦：共享区块归属、压缩范围判断和保留规则，适配器负责工具注册、轮次边界、上下文替换与会话持久化。DSH 是现有适配；Codex 及其他支持 PTC 的 harness 需要分别验证扩展能力，不共用 DSH 的安装命令。仅能程序化调用工具，不代表能安全改写模型的当前上下文。
