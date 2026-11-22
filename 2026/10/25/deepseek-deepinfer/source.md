# DeepSeek 推理框架 DeepInfer：一次请求是怎样变成答案的？

> DeepInfer 可以理解为 DeepSeek 面向大规模推理服务打造的高性能执行引擎。它的重点不是重新发明 Transformer，而是把模型加载、分布式并行、KV Cache、调度和生成过程组合成一条高效的生产链路。

## 先给结论

一次请求通常会经历：请求规范化、分词、Prefill、KV Cache 交接、Decode、采样和流式输出。DeepInfer 的性能来自多层协同：

- 把 Prefill 和 Decode 拆成不同资源池；
- 用投机解码减少大模型逐 token 的计算次数；
- 让 CPU 调度、网络传输和 GPU 计算重叠；
- 用 MoE 专家并行把模型计算分布到多张卡；
- 通过负载均衡、KV Cache 和结构化输出把单机引擎扩展成服务系统。

```mermaid
flowchart LR
    A[用户请求] --> B[请求规范化]
    B --> C[负载均衡]
    C --> D[Tokenizer\n文本 → token ids]
    D --> E[Prefill 资源池\n整段 prompt 前向]
    E --> F[KV Cache\n建立上下文记忆]
    F --> G[KV 交接\n缓存系统/高速网络]
    G --> H[Decode 资源池\n逐 token 生成]
    H --> I{投机解码}
    I --> J[Draft 候选]
    J --> K[Target 批量验证]
    K --> L[接受前缀/回滚]
    I --> M[普通单步采样]
    L --> N[采样与结构化输出]
    M --> N
    N --> O[流式返回]
    O --> P{结束?}
    P -- 否 --> H
    P -- 是 --> Q[最终响应]
```

## 1. 推理引擎到底负责什么

推理引擎把训练好的模型变成可调用的计算服务，主要负责：

1. 将模型权重加载到 GPU/NPU；
2. 管理请求队列、批处理和显存；
3. 执行 attention、MoE、采样等核心算子；
4. 保存和读取 KV Cache；
5. 在多卡、多机之间搬运 token、激活值和缓存；
6. 把生成结果以文本、JSON 或工具调用的形式返回。

DeepInfer 的公开实现主要面向 DeepSeek 模型，并在 vLLM 等推理系统的基础上继续做模型、内核和调度层面的定制优化。

## 2. Prefill 和 Decode：推理中的两个阶段

### Prefill：先把问题读完

输入文本先经过 tokenizer，变成 token id 序列。Prefill 阶段一次性处理整段 prompt，计算每一层 attention 所需的 Key 和 Value，并写入 KV Cache。

Prefill 的特点是：

- 输入 token 多；
- 矩阵计算密集；
- 适合批量并行；
- 首 token 延迟主要受它影响。

### Decode：逐步写出答案

Decode 从已有的 KV Cache 和最新 token 开始，每次生成一个或一小组 token，再把新的 K/V 追加回缓存。它的特点是：

- 每一步输入很短；
- 频繁访问显存和 KV Cache；
- 更容易受内存带宽和单用户时延限制；
- 需要持续批处理来提高整体吞吐。

可以把两者类比为：Prefill 是“读完题并建立草稿”，Decode 是“根据草稿逐字写答案”。

## 3. 为什么要做 PD 分离

Prefill 和 Decode 的硬件需求不同：Prefill 偏计算密集，Decode 偏内存访问和低延迟。如果把它们混在同一批 GPU 上，长输入可能阻塞正在生成答案的请求，许多短 Decode 任务也可能打断 Prefill 的大批量计算。

因此，生产系统通常把两者拆成两个资源池：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant L as 负载均衡
    participant P as Prefill 池
    participant K as KV Cache 系统
    participant D as Decode 池

    C->>L: 提交 prompt
    L->>P: 选择 Prefill 副本
    P->>P: 分词 + 整段前向
    P->>K: 写入 KV Cache
    P-->>L: 返回缓存句柄和首 token
    L->>D: 选择 Decode 副本
    D->>K: 读取或映射 KV Cache
    loop 生成循环
        D->>D: 读取 KV + 最新 token
        D-->>C: 流式返回 token
        D->>K: 追加新的 K/V
    end
```

PD 分离的收益是可以分别扩容和调度两个阶段；代价是需要处理 KV 传输、跨机拓扑、缓存生命周期和故障恢复。

## 4. 投机解码：先起草，再验收

普通 Decode 让大模型每次只决定下一个 token。投机解码增加一条 Draft 路径：较小或更快的模型先提出一串候选 token，Target 模型再一次性验证这些候选。

- 验证通过的连续前缀可以一次提交；
- 第一个不通过的位置之后需要回滚；
- 接受率越高，单位时间生成的 token 越多；
- Draft 成本、同步开销和模型差异会决定最终收益。

DeepInfer README 将 DSpark 和基于置信度的验证调度列为核心能力。它们的作用可以概括为：让候选生成和验证更好地匹配，把“多次单步计算”变成“少量批量验证”。

## 5. 零开销调度：让 GPU 少等一会儿

“零开销”不是调度真的没有成本，而是尽量把调度成本隐藏在 GPU 计算期间。CPU 可以在 GPU 执行当前 batch 时并行完成：

- 选择下一批请求；
- 更新请求队列；
- 准备 metadata；
- 管理 KV Cache；
- 发起网络传输；
- 组织下一轮 kernel 参数。

当下一批工作在上一批结束前准备好，GPU 就能减少空洞，Decode 的连续性也会更好。

## 6. 专家并行：把 MoE 模型摊到多张卡

MoE 模型包含许多专家网络。Router 会为每个 token 选择少数几个专家，专家并行（EP）把这些专家分布到不同 GPU：

```mermaid
flowchart LR
    A[输入 token] --> B[MoE Router]
    B --> C[Top-k 专家选择]
    C --> D1[GPU 0 专家]
    C --> D2[GPU 1 专家]
    C --> D3[GPU 2 专家]
    D1 --> E[结果汇总]
    D2 --> E
    D3 --> E
    E --> F[下一层]
    F --> G[EPLB 负载重平衡]
```

EP 的难点不只是切分权重，还包括 token 的跨卡交换、热门专家过载和通信拓扑。EPLB 的目标就是重新平衡专家负载，避免少数专家成为瓶颈。Attention 部分还可以配合数据并行和 balanced context parallelism，让长上下文的工作分配更均衡。

## 7. 从引擎到完整服务

一个可用的线上系统通常由几层组成：

| 层 | 主要职责 |
|---|---|
| API Gateway | 鉴权、限流、协议转换、流式连接 |
| Request Normalizer | 整理对话、工具、采样参数和输出 schema |
| Load Balancer | 在 Prefill/Decode 副本之间分配请求 |
| Prefill Pool | 处理长输入并建立 KV Cache |
| KV Cache System | 保存、传输和回收上下文缓存 |
| Decode Pool | 逐 token 生成并执行投机验证 |
| Sampler | 温度、top-p、停止条件和确定性采样 |
| Output Layer | 文本、JSON、结构化结果和工具调用 |

官方 README 也明确区分了“推理引擎”和“完整服务”：完整部署还需要 KV Cache 系统、Prefill/Decode 分离、数据并行副本的负载均衡等外围组件。

## 8. DeepInfer 的能力清单

公开 README 列出的重点能力包括：

- 优化 kernel、模型运行时和 sampler runtime；
- Attention DP / balanced CP；
- MoE EP + EPLB；
- DSpark 与置信度调度验证；
- SWA bounded replay；
- 异步调度和 zero-overhead batch scheduler；
- batch-invariant inference；
- deterministic sampling；
- structured outputs。

其中，batch-invariant inference 关注不同 batch 组成下的结果稳定性；deterministic sampling 关注可复现性；structured outputs 则服务于 JSON、schema 和 tool call 等机器可消费的结果格式。

## 9. 性能应该怎样理解

性能不能只看一个“提升百分比”。真实结果取决于：

- 模型版本和量化方式；
- GPU/NPU 型号与互联拓扑；
- 输入长度、输出长度和并发度；
- KV Cache 命中率；
- 投机 token 接受率；
- Prefill 与 Decode 的资源比例；
- 网络传输和调度开销。

因此，任何 60%–85% 一类的数字都应该被视为特定配置下的经验结果，不能直接当成所有部署环境的保证。

## 10. 最后用一句话记住它

**Prefill 负责读题并建立记忆，KV Cache 负责传递记忆，Decode 负责逐步写答案，投机解码负责先写草稿再批量验收，专家并行负责分摊模型计算，异步调度负责让 CPU、GPU 和网络尽量同时工作。**

## 参考资料

- [DeepInfer 官方仓库与 README](https://github.com/deepseek-ai/DeepInfer)
- [vLLM 项目](https://github.com/vllm-project/vllm)
- [SGLang 项目](https://github.com/sgl-project/sglang)
- [TensorRT-LLM 项目](https://github.com/NVIDIA/TensorRT-LLM)
