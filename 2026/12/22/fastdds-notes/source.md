# FastDDS 笔记：实体模型、QoS、发现与安全插件

> 原文作者为 **hurshi**，发表于 2022-04-14，于 2026-12-01 收录。原笔记内容已经整理进博客文章主体，不再加载独立 HTML，也不包含目录面板、主题切换、代码复制或图片放大交互。

正文覆盖 DDS 网络分层、FastDDS 实体模型、QoS、发现、UDP/TCP 通道、DDS-Security、动态数据类型、相关依赖与参考资料。保留原图作为静态插图，代码示例作为普通代码块展示。

## 阅读提示

- 原文主要基于 Fast DDS 2.6.0 文档并混合了其他时期资料，部署时请核对当前版本官方文档。
- 证书和私钥示例仅供学习，实际部署应通过合规流程签发、保存、轮换和撤销。
- 来源：[hurshi 原文《FastDDS：Data Distribution Service 笔记》](https://hurshi.github.io/2022/04/14/dds/)，[原文 Markdown](https://github.com/hurshi/hurshi.github.io/blob/master/_posts/2022-04-14-dds.md)。
