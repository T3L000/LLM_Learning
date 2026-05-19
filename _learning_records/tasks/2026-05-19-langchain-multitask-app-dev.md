# 学习任务：LangChain：多任务应用开发

## 基本信息

- 日期：2026-05-19
- 来源课程：`4-LangChain：多任务应用开发`
- 重点来源：课程 PDF
- 相关素材路径：`4-LangChain：多任务应用开发/1-LangChain：多任务应用开发.pdf`
- 状态：已完成

## 学习目标

- 理解 LangChain 的核心组件和 1.x 版本后的组织方式。
- 掌握 Chain、Tools、Agent、Memory、LCEL 的基本作用边界。
- 理解 ReAct 范式如何把推理和工具调用结合起来。
- 能区分 Agent 自动决策工具调用与 LCEL 显式编排任务链的适用场景。
- 形成后续构建知识客服、工具链组合、故障诊断 Agent 的设计思路。

## 总体理解

LangChain 是用于构建 LLM 应用的一套组件、接口和编排方式。它把模型、提示词、工具、记忆、索引、链和 Agent 拆成可组合模块，让开发者既可以用固定流程组织任务，也可以让模型根据问题自主选择工具并逐步完成任务。

这门课的主线不是单纯学 API，而是理解两种任务组织方式：

- **Chain / LCEL**：开发者预先定义流程，模型按步骤执行，适合流程清晰、可控的任务。
- **Agent / ReAct**：模型根据目标和工具描述动态决定下一步，适合需要搜索、计算、查询、诊断等多步决策任务。

## 核心概念

### LangChain 组件

- **Models / ChatModel**：封装大语言模型。普通 LLM 偏文本补全，ChatModel 更适合对话和工具调用。
- **Prompts**：管理提示词模板，把变量转换成模型可理解的输入。
- **Memory**：保存历史上下文，让多轮对话不再完全无状态。
- **Indexes**：组织文档加载、切分、向量化、检索等知识库流程。
- **Chains**：把 Prompt、LLM、Parser 等组件串起来形成固定流程。
- **Agents**：让模型判断该采取什么行动、调用什么工具、何时返回答案。
- **Tools**：把搜索、计算、数据库、文件系统、API 等外部能力交给 Agent 使用。

### LangChain 1.x 变化

- 包结构拆分更细：`langchain-core` 放抽象和 LCEL，`langchain-community` 放社区集成，合作伙伴包如 `langchain-openai` 独立维护。
- 官方子项目更明确：LangGraph 面向有状态复杂工作流，LangServe 面向 API 服务化，LangSmith 面向调试、评估和监控。
- API 风格转向 LCEL，用 `|` 组合 Runnable，而不是大量继承旧式 Chain 类。

## Chain 与 LCEL

最基础的 Chain 是 `PromptTemplate | LLM`。输入通过字典传入，key 对应 prompt 中的变量，执行方法使用 `invoke()`。

LCEL 的价值在于让多步任务像数据流一样组合：

- 串联：上一步输出自动进入下一步。
- 分支：可以用字典让多个子链并行生成字段。
- 流式：可以用 `stream()` 边生成边消费。
- 复用：每个子任务都可以独立测试和替换。

课程中的翻译、分析、回译示例体现了 LCEL 的典型模式：把任务拆成可组合的子链，再用 `|` 形成整体工作流。

## Tools 与 Agent

Agent 的核心是让 LLM 不只生成文本，而是能根据问题选择行动。行动可以是调用工具并观察结果，也可以是直接返回答案。

课程里提到的典型工具包括：

- `serpapi`：搜索当前信息或外部知识。
- `llm-math`：处理计算问题。
- 自定义工具：用 `@tool` 或 Tool 包装业务函数。

自定义工具时，工具名称、输入格式和描述非常关键。尤其是函数 docstring，它会影响 Agent 是否能理解工具用途，并在合适的时候调用。

## Memory

普通 Chain 和 Agent 默认可以是无状态的。Memory 的作用是把历史交互重新放回上下文，使模型能维持多轮对话。

常见记忆方式：

- **BufferMemory**：保存完整对话，简单直接，但上下文会不断增长。
- **BufferWindowMemory**：只保留最近 K 轮，控制上下文长度。
- **Conversation Summary Memory**：把历史压缩成摘要，适合长对话。
- **VectorStore-backed Memory**：把历史向量化，按相似度召回相关片段。

在 LangChain 1.x 风格中，可以用 `MessagesPlaceholder` 给 Prompt 留出历史消息位置，再用 `RunnableWithMessageHistory` 和 `session_id` 管理不同会话。

## ReAct 范式

ReAct 是本课最重要的 Agent 设计思想：模型在执行复杂任务时，不是直接给最终答案，而是在“思考、行动、观察”之间循环。

典型流程：

- Thought：分析当前要做什么。
- Action：选择工具。
- Action Input：给工具传入参数。
- Observation：读取工具返回结果。
- 重复上述步骤，直到模型判断可以输出 Final Answer。

这种方式的好处是把推理和外部事实连接起来，减少纯生成造成的幻觉，也让执行过程更可解释。

## 本地知识智能客服

课程中的本地知识客服案例把 ReAct 用在业务问答上。核心不是“把资料塞进 Prompt”，而是把业务数据封装为工具，例如：

- 查询产品名称，返回产品描述。
- 查询公司相关信息，回答企业背景或政策问题。

Agent 由 LLM、Prompt、工具、输出解析器和执行器共同组成。执行时，模型按模板生成 Thought/Action/Action Input，工具返回 Observation，最后再形成答案。

这个案例给我的启发是：知识客服的可靠性来自“工具边界清楚 + 工具描述准确 + Agent 执行过程可观察”，而不是只依赖模型记忆。

## 工具链组合设计

工具链组合案例包含三个工具：

- **文本分析工具**：统计文本信息，判断情感倾向。
- **数据转换工具**：在 JSON 和 CSV 之间转换。
- **文本处理工具**：统计行数、查找文本、替换文本。

整体流程是：

- 用户提交任务。
- Agent 分析任务需要哪些工具。
- Agent 按 ReAct 框架逐步调用工具。
- 系统整合多个工具结果，生成最终回答。

这里的关键点是 `agent_scratchpad`。它像 Agent 的草稿本，用来保存中间推理、工具调用和观察结果，让下一轮推理能接上前面的过程。

## 故障诊断 Agent

故障诊断 Agent 的价值在于把排障动作拆成工具，并让 Agent 根据症状决定调用顺序。

课程中的工具包括：

- **PingTool**：检查网络连通性和延迟。
- **DNSTool**：解析域名到 IP，定位 DNS 问题。
- **InterfaceCheckTool**：检查本地网络接口状态。
- **LogAnalysisTool**：分析日志中的超时、错误和异常。

一个典型链路是：先 DNS 解析，再 Ping 目标 IP，再检查本地接口，最后查日志。Agent 可以根据每一步观察结果继续推理，例如连通性和 DNS 都正常时，问题可能转向防火墙、代理或浏览器配置。

课程也提到 `AgentType.ZERO_SHOT_REACT_DESCRIPTION`：它会根据工具名称和描述自动生成 ReAct 提示词，让模型无需示例也能选择工具。

## Agent 与 LCEL 的取舍

课程用 `1-simple_toolchain.py` 和 `2-simple_toolchain.py` 对比了两种写法：

- Agent 方式：模型根据用户任务自动选择工具，适合“智能决策 + 多工具自动调度”的复杂场景。
- LCEL 方式：开发者明确指定流程、分支和调用顺序，适合步骤清晰、要求可控的任务链。

我的理解：

- 如果任务流程固定，优先用 LCEL，便于测试、复用和调试。
- 如果任务需要动态判断下一步，使用 Agent，但要加强工具描述、输入校验和执行日志。
- 如果任务有循环、有状态、多角色协作，应进一步考虑 LangGraph。

## Agent 平台对比

- **LangChain**：适合快速构建 RAG、工具调用、固定或半固定流程的 LLM 应用。
- **LangGraph**：适合复杂状态流、循环、多 Agent 协作。
- **Qwen-Agent**：适合结合通义千问生态、多模态、工具调用和 MCP 的场景。
- **Coze**：适合无代码 Bot 和轻量工作流快速上线。
- **Dify**：适合私有化部署、Prompt 编排、API 集成和企业应用。

选择建议：

- 无代码原型：Coze。
- 代码型快速原型：LangChain 或 Qwen-Agent。
- 复杂 Agent 系统：LangGraph。
- 企业私有化和平台化：Dify、Qwen-Agent 或 LangChain + LangGraph。

## 可复用结论

- 工具描述比工具数量更重要，描述不清会直接影响 Agent 调用质量。
- ReAct 的核心价值是让模型边推理边接触外部事实。
- Memory 不是越多越好，要根据任务选择完整历史、窗口历史、摘要或向量召回。
- LCEL 更像工程化数据流，Agent 更像动态任务调度器。
- 知识客服、工具链组合、故障诊断这类场景都可以抽象为“业务工具 + Agent/LCEL 编排 + 可观察执行日志”。

## 后续复习

- 复现基础链：`PromptTemplate | LLM | Parser`。
- 复现一个自定义工具，并观察 docstring 如何影响 Agent 调用。
- 对比同一个文本处理任务分别用 Agent 和 LCEL 实现的差异。
- 学 LangGraph 前，先把 ReAct 循环、`agent_scratchpad`、`RunnableWithMessageHistory` 理清楚。

## 本次记录边界

- 本记录仅总结课程 PDF 的学习要点。
- 不上传原始 PDF、课程代码、数据文件或压缩包。
- 配套案例代码可在本地课程目录中继续实践，实践完成后再单独追加任务记录。
