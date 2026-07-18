# 更新日志

## v1.0.1（2026-07-09）

### 修复
- 修复模式升级/降级规则中 Novice-AI Phase X 与全局 Fast Mode 可能混淆的问题
- 明确：用户敷衍或说不清时应使用 prompts.md 引导话术，而非自动降级为 Fast Mode

### 优化
- 完善 Fast Mode 执行细则，强制要求标注关键假设及每条假设出错的影响
- A/B 决策模板新增"影响范围"为必填项

---

## v1.0.0（初始版本）

### 核心功能
- 五种工作模式：Quick / Standard / Deep / Novice-AI / Fast
- L1-L4 分层决策框架
- A/B 决策题通用模板
- 暂定方案 v0.1 机制（已确认 / 待确认 / 默认假设 / 影响说明）
- 暂不做范围（Out of Scope）声明
- 最小闭环约束（一个角色+一个场景+一个动作+一个结果+一个兜底）
- 决策日志维护

### Reference 体系
- `deep-process-guide.md`：复杂业务系统分层分析指南
- `ai-novice-guide.md`：AI 新手 Phase 0→X 完整引导流程
- `prompts.md`：多场景话术库

### 设计原则
- 按需加载 reference，默认轻量
- 模式动态升降级
- 先定边界（L1/L2），再谈细节（L3/L4）
