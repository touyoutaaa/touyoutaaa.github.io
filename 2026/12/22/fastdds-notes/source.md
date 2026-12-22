# FastDDS 笔记：实体模型、QoS、发现与安全插件

> 这份 FastDDS 笔记以 eProsima Fast DDS 为主线，从 DDS 网络分层和实体模型讲到 QoS、发现、传输通道与安全插件。原文作者为 **hurshi**，发布于 2022-04-14；本地收录日期为 2026-12-01。

<p><a href="./fastdds-notes.html#authentication" target="_blank" rel="noopener noreferrer">直接打开原笔记的「身份鉴定」章节</a> · <a href="./fastdds-notes.html" target="_blank" rel="noopener noreferrer">在新标签页打开完整笔记</a></p>
<style>
.fastdds-notes-frame {
  display: block;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  height: 1200px;
  min-height: 1000px;
  margin: 1rem 0 1.5rem;
  border: 1px solid var(--shadow-color1, rgba(0, 0, 0, .18));
  border-radius: 12px;
  background: #fff;
}
.post-page .post-content iframe.fastdds-notes-frame {
  width: min(1500px, calc(100vw - 112px));
  max-width: none;
}
@media (max-width: 640px) {
  .fastdds-notes-frame { min-height: 820px; border-radius: 8px; }
  .post-page .post-content iframe.fastdds-notes-frame { width: calc(100vw - 32px); }
}
</style>
<iframe class="fastdds-notes-frame" src="./fastdds-notes.html" title="FastDDS：Data Distribution Service 笔记（hurshi）" loading="lazy" referrerpolicy="no-referrer" sandbox="allow-scripts" allow="clipboard-write" scrolling="no"></iframe>
<script>
(() => {
  const frame = document.querySelector(".fastdds-notes-frame");
  if (!frame) return;
  window.addEventListener("message", (event) => {
    if (event.source !== frame.contentWindow || event.origin !== "null") return;
    const data = event.data;
    if (data?.type !== "fastdds-notes-height" ||
        typeof data.height !== "number" || !Number.isFinite(data.height) ||
        data.height < 1 || data.height > 100000) return;
    const minHeight = window.matchMedia("(max-width: 640px)").matches ? 820 : 1000;
    frame.style.height = `${Math.max(minHeight, Math.ceil(data.height))}px`;
  });
})();
</script>

## 从 DDS 概念到 FastDDS 实现

笔记先从 DDS 所处的网络栈位置和“全局数据空间”视角切入，再落到 FastDDS 的分层架构与实体：Domain、Partition、Publisher、Topic 等对象如何组织发布订阅。接下来转向 QoS 策略，解释可靠性、历史深度、资源限制、存活性、截止时间、所有权和分区等策略如何共同影响交付行为。

在实现视角上，发现协议回答参与者和端点如何相互认识；通道层则涉及 UDP、TCP 等传输选项。读这些部分时，应把 DDS/RTPS 标准定义的交互与 FastDDS 的具体配置、版本实现区分开。

## 安全部分：身份鉴定、访问控制与加密

原文将 Fast DDS Security 拆为五类构建时插件：身份鉴定、访问控制、数据加密、日志和数据标签。身份鉴定章节以证书链为主线，区分共享的根证书、每个 DomainParticipant 的身份凭证、私钥，以及可选的证书吊销列表和私钥密码；随后介绍本地身份校验、远端凭证验证和发现阶段的认证握手。

访问控制继续使用签名后的 `governance` 与 `permissions` 文件描述 Domain、端点和 Topic 的安全策略；加密插件负责密码学操作和受保护消息。证书和私钥属于敏感材料，示例只应用于理解流程，实际部署要按当前官方文档建立签发、保存、轮换与撤销机制。

原文锚点：[身份鉴定](./fastdds-notes.html#authentication)、[访问控制](./fastdds-notes.html#access-control)、[数据加密](./fastdds-notes.html#encryption)。

## 阅读边界与版本提示

这是一份注明 2022-04-14 发布、于 2026-12-01 收录的历史实现笔记。内容引用 Fast DDS 2.6.0 文档，也混合了其他时期的资料；它适合建立架构与安全插件的概念地图，不应直接当作当前版本的配置手册。部署前请核对 [Fast DDS 当前 Security 文档](https://fast-dds.docs.eprosima.com/en/latest/fastdds/security/security.html)和所安装版本的说明。

作者与来源已在原笔记中保留：[hurshi 原文《FastDDS：Data Distribution Service 笔记》](https://hurshi.github.io/2022/04/14/dds/)。

若想先建立协议级整体认识，可接着阅读 [DDS 中间件交互图解](/2026/12/18/dds-middleware-interaction/)。
