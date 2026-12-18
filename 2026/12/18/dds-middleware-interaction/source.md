# DDS 中间件交互图解：从发现匹配到可靠重传

> DDS 不只是“发布者把消息发给订阅者”。一条样本从应用写入到远端应用取出，中间还要经过类型化数据模型、端点发现与匹配、序列化、RTPS 报文、可靠性状态机，以及 History、WaitSet 和共享内存等运行时机制。

下面先用一条温度样本串起主要路径，再用交互图解拆开规范、发现、编码、重传和内存细节。

<p><a href="./visualization.html" target="_blank" rel="noopener noreferrer">在新标签页打开完整交互图（29 个视图）</a></p>
<style>
.dds-visualization-frame {
  display: block;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  height: 1000px;
  min-height: 900px;
  margin: 1rem 0 1.5rem;
  border: 1px solid var(--shadow-color1, rgba(0, 0, 0, .18));
  border-radius: 12px;
  background: #fff;
}
.post-page .post-content iframe.dds-visualization-frame {
  width: min(1500px, calc(100vw - 112px));
  max-width: none;
}
@media (max-width: 640px) {
  .dds-visualization-frame {
    min-height: 780px;
    border-radius: 8px;
  }
  .post-page .post-content iframe.dds-visualization-frame {
    width: calc(100vw - 32px);
  }
}
</style>
<iframe class="dds-visualization-frame" src="./visualization.html" title="DDS 中间件交互图解，包含 29 个交互视图" loading="lazy" referrerpolicy="no-referrer" sandbox="allow-scripts" scrolling="no"></iframe>
<script>
(() => {
  const frame = document.querySelector(".dds-visualization-frame");
  if (!frame) return;
  window.addEventListener("message", (event) => {
    if (event.source !== frame.contentWindow || event.origin !== "null") return;
    const data = event.data;
    if (data?.type !== "dds-visualization-height" ||
        typeof data.height !== "number" || !Number.isFinite(data.height) ||
        data.height < 1 || data.height > 10000) return;
    frame.style.height = `${Math.max(900, Math.ceil(data.height))}px`;
  });
})();
</script>

## 一句话看懂 DDS

DDS（Data Distribution Service）提供以数据为中心的发布—订阅通信。应用通过 **DataWriter** 写入某个 Topic 的类型化样本，匹配的 **DataReader** 则从自己的接收历史中读取样本。发送端不必知道接收端的地址；中间件根据 Domain、Topic、数据类型和 QoS 发现并匹配端点，再选择合适的数据路径。

可以把这条路径概括为：

**应用写入 → Writer History → 序列化 → RTPS DATA / DATA_FRAG → 传输 → Reader History → 应用读取或取走**

这不是每次 `write()` 都必然穿过网卡的固定流水线：同机通信可能走共享内存等优化路径；具体传输和调度也会受 DDS 实现、配置与 QoS 影响。

## 从温度探头到看板：先发现，再传数据

假设采集板发布 `RoomTemperature`，监控看板订阅相同主题。两边各自创建 DomainParticipant、Publisher/Subscriber 和 DataWriter/DataReader。真正开始匹配之前，参与者与端点需要先互相认识：

1. **SPDP 发现参与者**：交换参与者标识、地址、租约等信息，让对端知道“这个 Domain 里还有谁”。
2. **SEDP 发现端点**：通告 Writer/Reader 的 GUID、Topic、数据类型和 QoS 等端点元数据。
3. **本地检查兼容性**：Topic 名称、类型与请求/提供的 QoS 必须满足匹配规则。发现对端不等于端点一定能通信。
4. **传送样本**：匹配后，Writer 发送带有序列号和数据载荷的 RTPS 子消息；Reader 将样本放入 History，供应用通过 `read()` 或 `take()` 获取。

这里的“发现”是控制面，“样本交付”是数据面。理解这两条路径分开，排查“节点看得到但收不到数据”会容易很多。

## 可靠传输：丢了 42 号样本会发生什么

在 `RELIABLE` 模式下，Writer 通常需要在 History 中保留尚未确认的样本。Reader 通过心跳与 ACKNACK 等 RTPS 交互告知接收进度和缺失序列号；Writer 据此重发缺失数据。大样本还可能拆成 `DATA_FRAG` 分片，再由接收端重组。`GAP` 则可用于表达某些序列号不会再发送。

`BEST_EFFORT` 不承担同样的确认与补发成本，适合允许少量丢失且更看重时效的场景。可靠性不是“永不丢包”的魔法：History 深度、资源限制、网络中断和 Writer 生命周期等配置都会影响应用最终能观察到什么。

## 规范各管一层

交互图把规范族放在同一张图里，方便区分它们解决的问题：

- **DCPS**：应用可见的实体、Topic、实例、读写与 QoS 语义。
- **DDS-XTypes**：数据类型的描述、演进与类型兼容；图中也展示 IDL、TypeObject 与 XCDR1/XCDR2。
- **DDSI-RTPS**：对端发现、线上子消息、序列号和可靠传输交互。
- **DDS-Security**：身份认证、访问控制、加密等安全插件机制。
- **DDS-XML**：以配置文件描述类型、Domain、参与者、端点和 QoS 配置档案。

一个容易混淆的点：Topic 负责把名称、数据类型与 QoS 语义关联起来；具体样本如何编码成字节，则属于序列化表示。图里的报文字节视图是用于学习字段边界的构造示例，标注为 56 字节的单个 DATA，不包含 UDP/IP 头；它不是对任意实现抓包结果的承诺。

## 29 个视图怎样读

交互图分为五组，建议按下面顺序浏览：

1. **架构与协议**：规范族、发布订阅示例、参与者发现、丢包重传和 RTPS 报文字节。
2. **数据模型与编码**：写入路径、实例缓存、生命周期、类型演进、字节对齐与标识体系。
3. **发现与端点匹配**：内置端点、匹配矩阵、QoS 协商、远端代理、安全握手和独占所有权。
4. **RTPS 可靠传输**：分片重组、确认位图、GAP、多 Reader、收包解析、心跳时机与晚加入。
5. **运行时与内存**：读取与取走、WaitSet 唤醒、时间策略、写入背压和共享内存。

初读可以只跟一条消息：**先看谁发现了谁，再看 Writer 如何生成 DATA，最后看 Reader 如何确认或请求重传**。需要排查实现问题时，再分别检查 Topic/类型、QoS、序列号与 History 资源。

## 和 ROS 2 的关系

ROS 2 常通过 RMW（ROS Middleware）抽象层接入 DDS 实现，但 ROS 2 的通信 API 不等于 DDS 规范本身，具体可用特性和行为也会受所选 RMW/DDS 实现及配置影响。把 DDS 的通用模型与某个厂商实现的优化（例如共享内存传输）区分开，能避免把实现细节误当成协议保证。

> 图解用于建立协议与运行时的心智模型；阅读具体系统的行为时，仍应以所用 DDS 实现的配置和官方文档为准。
