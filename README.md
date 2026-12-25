<div align="center">

<img src="assets/banner.svg" alt="赵奎印" width="100%">

**Agent 开发 · 检索增强 · 记忆系统 · 多模态生成**

[![CUG](https://img.shields.io/badge/中国地质大学（武汉）-硕士在读-1d4ed8)](https://www.cug.edu.cn/)
[![AGI Saber](https://img.shields.io/badge/项目-AGI%20Saber-4C6EF5)](https://github.com/PepsiCo24/AGI_Saber)
[![DrawOffer](https://img.shields.io/badge/协作-DrawOffer-0f766e)](https://github.com/DrawOffer)
[![Blog](https://img.shields.io/badge/CSDN-技术博客-fc5531)](https://blog.csdn.net/2301_79227549)

</div>

我是赵奎印，目前在中国地质大学（武汉）攻读计算机科学与技术硕士一年级，本科毕业于河南工业大学。平时主要做智能体应用：把文档检索、长期记忆和工具调用做成可以真正跑起来的系统，也参与多模态生成评测与推理优化。

<img src="assets/focus.svg" alt="当前关注：AGI Saber、DrawOffer、社区实践" width="100%">

## 代表项目 · AGI Saber

**[AGI_Saber](https://github.com/PepsiCo24/AGI_Saber)** 是我负责的多模态智能体工作台。它把对话、知识库、文档管理和工具调用放在同一套运行时里，重点能力是检索和记忆。

<p align="center">
  <img src="https://raw.githubusercontent.com/PepsiCo24/AGI_Saber/python/docs/assets/workspace.png" alt="AGI Saber 工作台" width="92%">
</p>

| 能力 | 做法 |
|---|---|
| **三路混合检索** | Milvus 语义向量、Elasticsearch BM25、Neo4j 知识图谱一起召回，再用 RRF 按排名融合 |
| **三层记忆** | 短期滑动窗口、长期 Embedding / TF 召回、用户偏好；支持去重、合并、衰减和过期淘汰 |
| **图增强** | 知识图谱补跨文档关联，记忆图谱用关系边扩展间接相关历史 |
| **智能体执行** | 按问题在对话、RAG、单工具和 ReAct 之间路由，配合沙箱、快照、重试和取消 |

技术栈：Python、FastAPI、Milvus、Elasticsearch、Neo4j、PostgreSQL、Docker。

仓库里可以继续看 [核心亮点](https://github.com/PepsiCo24/AGI_Saber/blob/python/docs/highlights.md) 和 [启动说明](https://github.com/PepsiCo24/AGI_Saber/blob/python/docs/getting-started.md)。

## DrawOffer 协作

我是 [DrawOffer](https://github.com/DrawOffer) 组织成员。DrawOffer 职绘做 AI 求职助手，覆盖简历编辑、岗位管理和面试准备；团队也维护 LinkRag 等检索相关项目。

公开可核对的协作包括：

- 在 [DrawOffer/drawoffer](https://github.com/DrawOffer/drawoffer) 反馈并跟进简历导入问题：PDF 解析失败时页面只显示耗时，看不到原因。[Issue #8](https://github.com/DrawOffer/drawoffer/issues/8)
- 反馈 AI 批量修改简历时工具调用部分失败，后续修复改为先校验再整批提交。[Issue #9](https://github.com/DrawOffer/drawoffer/issues/9)

相关入口：[官网](https://www.drawoffer.com) · [桌面客户端](https://github.com/DrawOffer/drawoffer) · [LinkRag](https://github.com/DrawOffer/LinkRag) · [求职 Skills](https://github.com/DrawOffer/drawoffer-skills)

## 社区参与

- **[AGI-Core](https://github.com/AGI-Core)**：Agent 与人工智能技术社区成员，关注智能体架构、记忆系统和 RAG 实践。社区公开项目见 [AGI-engine](https://github.com/AGI-Core/AGI-engine)。
- **开源问题定位**：在社区项目里复现缺陷、对照代码路径，并把现象、预期和修复方向写成可跟进的 issue。
- **技术写作**：[CSDN 博客](https://blog.csdn.net/2301_79227549)，高校推广大使，原创 50+ 篇，访问量 3 万+。

## 教育与经历

| 时间 | 经历 |
|---|---|
| 2026.09 – 2029.06 | 中国地质大学（武汉）· 计算机科学与技术 · 硕士 |
| 2022.09 – 2026.06 | 河南工业大学 · 计算机科学与技术 · 本科 · GPA 3.5/5.0 |
| 2026.09 – 至今 | 南京开为网络科技 · 科研实习 · 多模态生成评测与推理优化 |
| 2024.11 – 2025.02 | 天津天元信息技术 · Agent 开发实习 · RAG 与记忆系统 |

本科阶段获得校级二等奖学金、三好学生和优秀毕业生。

## 重点奖项

| 奖项 | 成绩 |
|---|---|
| 第十九届“挑战杯”课外学术科技作品竞赛 | 省级特等奖 |
| 第十六届全国大学生数学竞赛（非数学 A 类） | 省级一等奖 |
| CCPC 河南省大学生程序设计竞赛 | 铜奖 |
| 第十五届蓝桥杯软件 C++ B 组 | 省级二等奖 |
| 2024 全国大学生数学建模竞赛 | 省级三等奖 |
| “小美赛”数学建模竞赛 | M 奖 |

第一作者论文《基于 YOLOv12 与大模型协同的医学影像脑部肿瘤智能检测系统》发表于《电脑知识与技术》2026 年第 22 卷第 21 期，对应项目见 [YOLOv12_braintumor](https://github.com/PepsiCo24/YOLOv12_braintumor)。

## 其他公开项目

| 项目 | 说明 |
|---|---|
| [QiXia-Web](https://github.com/PepsiCo24/QiXia-Web) | 栖霞山数字导览与地图可视化 |
| [LLM_MCP_RAG](https://github.com/PepsiCo24/LLM_MCP_RAG) | LLM、MCP 与 RAG 实验 |
| [AgentDock](https://github.com/PepsiCo24/AgentDock) | Agent 相关工具与界面实验 |
| [MyPaper](https://github.com/PepsiCo24/MyPaper) | 遥感检测与论文实验代码 |

## 技术方向

`Python` · `PyTorch` · `RAG` · `Agent` · `LangGraph` · `Milvus` · `Elasticsearch` · `Neo4j` · `PostgreSQL` · `Docker`

感兴趣的方向是检索质量、长期记忆、工具执行稳定性和多模态生成评测。欢迎通过 Issue 交流项目使用和实现细节。
