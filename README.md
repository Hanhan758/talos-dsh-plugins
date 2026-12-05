# TALOS DSH Plugins（公开插件合集）

本仓库是 **TALOS 生态面向 DeepSeek Harness（DSH）的公开插件 Monorepo**，统一承载所有对外公开的 DSH 插件，减少单插件分仓带来的维护与检索分散。

## 插件货架

| 插件目录 | 插件名称 | 说明 | 许可 |
| :--- | :--- | :--- | :--- |
| [`packages/teaching-pen`](packages/teaching-pen) | **TALOS 教学画笔** | DeepSeek Harness 语音白板插件（基于 Excalidraw，支持语音画图、课堂转写与多页画布） | 非商业学习许可（见目录内 `LICENSE`） |

## 目录规范

- `packages/<plugin-name>/`：每个独立公开插件拥有自包含的源码、说明文档与各自的 `LICENSE` / 第三方声明。
- 孵化期或暂未公开的插件位于私有仓 `talos-dsh-lab`，成熟公开后再迁入本仓。
- TALOS 核心框架与超级大脑主线见 [talos-framework](https://github.com/Hanhan758/talos-framework) 与 [talos-superbrain-releases](https://github.com/Hanhan758/talos-superbrain-releases)。
