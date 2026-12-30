<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="HXIAO6 · AI agent systems · Retrieval and evaluation">
</picture>

我用 Python 和 TypeScript 开发智能体应用，关注两个问题：**答案依据哪段原文，智能体实际做了什么？**

## 精选项目

### [AgentLens](https://github.com/HXIAO6/AgentLens)　智能体执行追踪与评测

把 Codex、DSH 和 WorkBuddy 的工具调用、文件变更与最终回答放在同一条时间线上。选中同一个任务，就能对比不同智能体的执行路径、重试和用量。

**150 组对照题**　·　**25 项能力**　·　[查看评测设计](https://github.com/HXIAO6/AgentLens#题库与智能扩充)　·　[阅读轨迹分析代码](https://github.com/HXIAO6/AgentLens/blob/main/frontend/src/behavior.ts)

### [miniAgent 3.0](https://github.com/HXIAO6/miniAgent3.0)　多用户知识库助手

编辑者上传资料，成员在各自的会话里提问，再从回答跳回原文。后台任务负责文档入库，检索端融合关键词与语义召回，按工作区控制资料访问。

**6 个容器服务**　·　**3 种成员角色**　·　[本地部署](https://github.com/HXIAO6/miniAgent3.0#本地运行)　·　[查看隔离测试](https://github.com/HXIAO6/miniAgent3.0/blob/main/tests/test_m1_workspace_isolation.py)

---

[miniAgent 基础实现](https://github.com/HXIAO6/miniAgent)　 / 　[个人知识库 2.0](https://github.com/HXIAO6/miniAgent2.0)　 / 　[Email · hx2506642408@163.com](mailto:hx2506642408@163.com)
