# 04-patterns/ — 写法范式层

> 让 AI 知道:**典型页面的标准做法剧本。**
> AI 价值最高的引用层 — 大部分页面任务都是"按模式做",AI 拿到模式就能写出 80 分代码。

---

## 这一层放什么

- `list-page-pattern.md` — 列表查询页
- `detail-page-pattern.md` — 详情页
- `form-page-pattern.md` — 表单页
- `dashboard-pattern.md` — 图表看板
- `data-adapter-pattern.md` — 接口 ↔ 视图模型 ↔ 业务状态 三层 adapter
- `loading-error-empty-pattern.md` — 三态处理
- `cross-subapp-jump-pattern.md` — 跨子应用跳转(如有微前端)

---

## 每个 pattern 文档的强制结构

```
## Pattern: <名称>
### 适用场景
### 不适用场景
### 前置条件
### 标准步骤
### 涉及的组件
### 涉及的 ADR(反向引用)
### 完成判定(lint / 测试 / 手工验证)
### 此 pattern 不解决的问题
```

---

## 写作守则

- **每个 pattern 必须有反向引用** — 引用对应 ADR 和组件文档
- 没有反向引用的 pattern 是孤立文档,AI 不会真正用到
- 每个 pattern 末尾的"不解决的问题"和"适用场景"一样重要 — 防止 AI 把列表页 pattern 套到详情页

---

## 与其他目录的边界

- **vs `03-components/`**:见 `03-components/README.md`
- **vs `02-architecture/`**:02 讲系统骨架,04 讲页面剧本

---

## 注意

- 本目录已包含一个样例 `list-page-pattern.md.template`
- 样例**偏 Vue 中后台风格**(基于 Vue 2.6 项目沉淀),其他技术栈可作为**结构参考**,具体内容自行替换

---

## MVP 阶段建议

- 先写 1 个 pattern(项目里出现频率最高的那种)
- 其他 pattern 等做完 3 次相似任务后再抽

---

## AI 注意

- 做任何典型页面任务前,先查本目录是否有对应 pattern
- 没有对应 pattern → 按现有 pattern 的结构推断,做完后告诉我可以新增一个 pattern