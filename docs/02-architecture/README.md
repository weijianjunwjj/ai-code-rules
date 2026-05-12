# 02-architecture/ — 技术架构层

> 让 AI 知道:**这套系统的技术形状。**
> 子应用关系 / 状态边界 / 构建链路 / 历史决策。

---

## 这一层放什么

- `system-overview.md` — 整体架构图、子应用关系
- `microfrontend.md` — 微前端约定、跨子应用通信(如有)
- `state-management.md` — **核心** — Vuex / 页面级 store / 组件 data 各自适用边界
- `routing.md` — 路由结构、跨子应用跳转、参数传递
- `build-pipeline.md` — 构建配置、cache 用法、产物形态
- `decisions/` — ADR 子目录

---

## ADR 子目录

架构决策本质是"技术形状的版本化历史",所以 ADR 挂在本目录下。

- `decisions/0000-adr-template.md` — 标准模板
- `decisions/0001-example-adr.md` — 完整样例

---

## 写作守则

- **ADR 只增不删** — 决策变了开新 ADR,旧的标 `Superseded by ADR-XXXX`
- ADR 用四段式:Context / Decision / Consequences / Alternatives Considered
- 每个 ADR 必须有 `AI 注意` 节,写"AI 可能会怎么绕回老路"
- 架构图用 mermaid 或 ASCII,避免外链 PNG

---

## 与其他目录的边界

- **vs `01-context/`**:01 讲业务为什么需要这种架构,02 讲架构怎么实现
- **vs `03-components/`**:02 讲"状态层 / 路由层 / 通信层"宏观骨架,03 讲"具体组件单体"
- **vs `04-patterns/`**:02 讲"系统的骨架",04 讲"页面的剧本"

---

## AI 注意

- 提架构建议前,**必须**先读 `decisions/` 下所有 ADR
- 看到 ADR 标 `Superseded`,以最新 ADR 为准