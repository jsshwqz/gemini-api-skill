---
name: gemini-api-own
description: Write code that calls the Gemini API or integrate Gemini into cua-hub / InnoForge. Use for Gemini/哈吉米 API integration, function calling, structured output, multi-turn chat, and vision input. Verify current models and SDK from official docs at task time; do not hardcode volatile model lists.
---

# Gemini API（自有精简技能）

写调用 Gemini API 的代码、或把 Gemini 接进 cua-hub / InnoForge 时用这一份。
2026-12-29 自建，起因是核实谷歌开源 gemini-skills 一文后决定不装六个包、
只留自己用得上的。原则：**知识用文字，调用用 Rust；易变的东西不写死。**

## 第一条：先查现行文档，再写代码

模型名、SDK 包名与版本、接口形态改得快，凭记忆写必过期。开工前先核对
官方文档现行说法（ai.google.dev 的 Gemini API 文档与模型列表），把查到的
模型 ID、SDK 版本、接口入口写进本次任务记录，并注明查证日期。
本技能故意不列模型清单——清单写在这里，三个月后就是错的。

- 新代码优先用官方现行推荐的接口形态；老接口只在维护存量代码时用，
  并在交付时说明迁移代价。
- 用户明确指定某个模型时按用户指定的写；若该模型已下线或改名，
  明说并给出替代，不要悄悄换掉。

## 现行接口硬约束（2026-12-29 对照上游核实）

事实核自 `google-gemini/gemini-skills` 上游仓库（提交 `f4f25e3`，2026-12-18，Apache-2.0，
此处只提炼事实并自行改写）。查证当日当前云主机直连 `aistudio.google.com` 返回 503，
未能在线拉取文档页；正式写代码前仍须按第一节在可访问谷歌的网络里复核在线页。

- **现行主力接口是 Interactions API**：REST 为 `POST /v1/interactions`（beta 功能走
  `POST /v1beta/interactions`）；老接口 `POST /v1beta/models/{model}:generateContent`
  只在维护存量代码时用，并说明迁移代价。
- **多轮与留存绑定**：Interactions 默认 `store=True`（付费层留存 55 天、免费层 1 天）。
  用 `previous_interaction_id` 串服务端历史必须保持 `store=True`；设 `store=False` 会同时
  禁用 `previous_interaction_id` 和 `background=True`。
- **`v1` 与 `v1beta` 路由 404 坑**：官方 SDK >= 3.0.0 默认走稳定 `v1`，但语音 `speechConfig`、
  音频转写、音乐、Decisions API、Managed Agents 等只在 `v1beta` 开放；漏指定 `v1beta` 会报
  HTTP 404 或 400 `Unknown name 'speechConfig'`（SDK 可用 `GOOGLE_GENAI_API_VERSION=beta`
  或初始化参数开启）。Rust 走 REST 时把 API 版本放配置，按端点要求选路径，别全局写死一个版本。
- **废弃黑名单（黑名单耐过期，白名单不写死）**：维护新代码禁用旧模型族 `gemini-2.5-*`、
  `gemini-2.0-*`、`gemini-1.5-*` 及旧 SDK `google-generativeai`、`@google/generative-ai`。
  用户点名旧模型仍按前文处理：明说已废弃、给现行替代，不悄悄换掉。
- **返回结构是 `steps` 数组**（不是 `candidates[].content.parts`）：常见步骤类型有
  `user_input`、`model_output`、`thought`（思考签名在 `thought.signature` 字段）、
  `function_call`（`id`/`name`/`arguments`）、`function_result`（回填传 `call_id`/`name`/`result`）。
  最终文本取末尾连续 `model_output` 步骤的 text 拼接。结构化输出参数为顶层 `response_format`，
  具体 schema 格式查当次在线文档。
- **流式 SSE 事件**：`interaction.created` → 多组 `step.start` / `step.delta` / `step.stop` →
  `interaction.completed`（用量在 `event.interaction.usage`）。delta 类型含 `text` 与
  `thought_signature`（同样原样累积回传）。Rust 反序列化遇到未知 step/event/delta 类型应容错跳过，
  不要因新增字段直接解析失败中断流。
- **直接抓机器可读 `.md` 文档与 OpenAPI（比翻网页 HTML 准）**：
  概览 `https://aistudio.google.com/docs/interactions-overview.md`、
  思考签名 `https://aistudio.google.com/docs/thought-signatures.md`、
  函数调用 `https://aistudio.google.com/docs/function-calling.md`、
  结构化输出 `https://aistudio.google.com/docs/structured-output.md`、
  文本 `https://aistudio.google.com/docs/text-generation.md`、
  流式 `https://aistudio.google.com/docs/streaming.md`、
  迁移对照 `https://aistudio.google.com/docs/migrate-to-interactions.md`、
  OpenAPI `https://aistudio.google.com/api-reference/interactions.openapi.json`。

## 选模型按活选，不按名气选

- 日常对话、分类、抽取、批量处理：选快而便宜的档。
- 复杂推理、长代码审查、多文件分析：选强档，并说明贵在哪。
- 视觉理解（截图、照片）：确认所选模型支持图像输入再写代码。
- 嵌入向量 / RAG：单独确认嵌入模型与维度，别和对话模型混用。
- 实时音视频、视频生成、3D 世界生成：本技能不覆盖，真要用时单独立项评估，
  不要顺手塞进现有工具集。

## 密钥与费用

- API 密钥只走环境变量或安全存储，绝不写进代码、仓库、聊天和日志。
- Google AI Pro / Ultra 订阅不等于 API 额度；API 调用单独计费，
  上线前先确认计费方式、免费层限额和超额行为。
- 给调用加费用熔断：单次 token 上限、每日预算、超时与重试次数封顶。
  重试只对可重试错误（限流、服务端错误）做，带退避，不无限重试。

## 写调用代码的固定检查单

1. 多轮对话：历史怎么传、服务端状态还是客户端拼历史，按现行文档确认；
   系统指令、工具定义等参数若是每轮作用域，每轮都要重传，别假设服务端记住。
2. 思考签名一类不透明字段：原样保存、原样回传，不解析、不丢弃、不改写。
3. 函数调用：自己写执行循环——模型出调用意图，本地校验参数后执行，
   结果回填再继续；工具参数按不可信输入处理，执行前过权限检查。
4. 结构化输出：用 schema 约束并在本地再校验一遍，校验不过走修复或报错，
   不要直接把模型输出当可信数据入库。
5. 流式输出：处理中断、半截 JSON 和取消；落盘/入库等副作用等完整结果再做。
6. 文件与多模态输入：确认大小、格式、保留时长与隐私口径，
   私人文件不上云，除非用户明确同意。
7. 错误处理：区分参数错误、限流、配额、模型不存在、内容拦截，
   分别给出可读的中文报错，不把原始堆栈甩给用户。

## 接进 cua-hub 时（Rust 层）

- 做成一个可发现的工具入口，子能力靠 discover 暴露，不新增一堆常驻工具，
  守工具预算（一进一出）。
- 模型名、接口版本、超时、预算放配置文件，不写死在代码里；
  谷歌改版时改配置，不重新编译。
- 与现有模型线（如商汤）并排，统一请求/响应结构，方便多模型对照与审查；
  审查用干净上下文，不让模型自证。
- 先写 mock 测试和录制的响应夹具，再接真密钥联调；
  联调结果报实测数字，不报“应该能用”。

## 更新维护

- 每次真用之前顺手核对一次官方模型列表与 SDK 版本，过期就改本文件并记日期。
- 发现官方技能包有值得借鉴的新做法时，只记观察、自己改写，不整包搬运。
- 本文件只保留我们真用到的；用不上的能力不预先写进来。
