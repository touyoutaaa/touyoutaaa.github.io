# Isaac Sim 6.1 机器人仿真交互手册：从 USD 场景到 ROS 2 闭环

> 这份交互手册以 **Isaac Sim 6.1.0 GA / Kit SDK 110.3.0** 为版本背景，用 36 个小视图把机器人仿真的主要模块串起来。图中的流程与数值是教学示意和简化计算，并没有实际启动 Isaac Sim 仿真引擎。

<p><a href="./guide.html" target="_blank" rel="noopener noreferrer">在新标签页打开完整交互手册（36 个视图）</a></p>
<style>
.isaac-guide-frame {
  display: block;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  height: 1000px;
  min-height: 900px;
  margin: 1rem 0 1.5rem;
  border: 1px solid var(--shadow-color1, rgba(0, 0, 0, .18));
  border-radius: 12px;
  background: #131618;
}
.post-page .post-content iframe.isaac-guide-frame {
  width: min(1500px, calc(100vw - 112px));
  max-width: none;
}
@media (max-width: 640px) {
  .isaac-guide-frame { min-height: 780px; border-radius: 8px; }
  .post-page .post-content iframe.isaac-guide-frame { width: calc(100vw - 32px); }
}
</style>
<iframe class="isaac-guide-frame" src="./guide.html" title="Isaac Sim 6.1 机器人仿真交互手册，包含 36 个视图" loading="lazy" referrerpolicy="no-referrer" sandbox="allow-scripts" scrolling="no"></iframe>
<script>
(() => {
  const frame = document.querySelector(".isaac-guide-frame");
  if (!frame) return;
  window.addEventListener("message", (event) => {
    if (event.source !== frame.contentWindow || event.origin !== "null") return;
    const data = event.data;
    if (data?.type !== "isaac-sim-guide-height" ||
        typeof data.height !== "number" || !Number.isFinite(data.height) ||
        data.height < 1 || data.height > 10000) return;
    const minHeight = window.matchMedia("(max-width: 640px)").matches ? 780 : 900;
    frame.style.height = `${Math.max(minHeight, Math.ceil(data.height))}px`;
  });
})();
</script>

## 一条仿真闭环

理解 Isaac Sim 时，可以沿着一条机器人闭环来看：先把 USD 场景和机器人资产组织进 Stage，再确认 Prim、关节、碰撞体和物理后端；随后推进仿真时钟，由驱动和控制逻辑更新机器人状态；相机、LiDAR、IMU 等传感器生成观测，经 ROS 2 Bridge/DDS 送到外部节点；最后结合 TF、里程计和 Nav2 检查规划与控制是否闭环。

这条路径把“场景描述、物理计算、传感器渲染、消息通信、机器人控制”分成了不同边界。遇到车不动、点云错位或时钟不同步时，先定位是哪一段断开，通常比从一个大场景里盲目改参数更有效。

## 六个模块，36 个交互视图

1. **仿真架构与启动**：Kit、Fabric、SimulationApp、三套时钟、6.1 迁移变化与运行条件。
2. **OpenUSD 与机器人**：Stage/Prim 树、图层与引用、坐标变换，以及 URDF 导入后的检查。
3. **物理与运动控制**：刚体、碰撞、Articulation、PhysX 与 Newton 后端、摩擦、关节调参、差速底盘和里程计误差。
4. **传感器与渲染**：成像链路、针孔投影、深度和外参、RTX LiDAR、物理传感器与多速率采样。
5. **ROS 2 与导航**：Drive Graph、TF、仿真时间、DDS 联通、ROS 2 Control 和 Nav2 闭环。
6. **合成数据与学习**：Replicator 标注、域随机化、Isaac Lab 并行环境、策略部署与性能预算。

交互页可以通过章节菜单和前后翻页切换视图，也能展开总览目录。部分视图提供选择项、滑杆或逐步演示，用来观察一个参数改变后，系统关系与简化结果如何变化。

## 建议的阅读顺序

第一次阅读可以先看 **系统分层 → 三套时钟 → 舞台树 → URDF 导入 → 差速底盘 → 传感器采样 → DDS 联通 → TF 与仿真时间 → Nav2 闭环**。如果关注训练数据或策略，再继续看 Replicator、并行环境与策略部署。

### 使用边界

仿真手册覆盖的是概念和排查路径，不代替具体安装环境或真实仿真测试。PhysX/Newton 的支持范围、6.1 迁移行为和 ROS 2 集成细节应按当前安装版本及官方文档核对。可从 [Isaac Sim 6.1.0 官方文档](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/) 开始查阅。

如果重点是 ROS 2 节点发现、QoS 匹配和 RTPS 可靠重传，可接着看 [DDS 中间件交互图解](/2026/12/18/dds-middleware-interaction/)。
