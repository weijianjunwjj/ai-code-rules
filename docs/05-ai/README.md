# 05-ai/ — AI 协作专属层

> **只为 AI 而写的内容。**
> 其他 5 层是项目通用知识 + AI 共享,这一层是 AI 专属增量。

---

## 这一层放什么

- `anti-patterns.md` — AI 最容易犯的错(错例代码 + 为什么错 + 正确代码)
- `forbidden-suggestions.md` — 已被否决的方案,反向警戒清单
- `review-checklist.md` — AI 产出代码的 review 清单
- `prompt-templates/`(可选)— 常见任务的 prompt 模板

---

## 三个核心文件的边界

| 文件 | 管什么 | 输出形式 |
|---|---|---|
| `anti-patterns.md` | 错误写法 | 错误代码 + 正确代码 |
| `forbidden-suggestions.md` | 已否决方案 | 否决理由 + ADR 链接 |
| `review-checklist.md` | review 标准 | checklist 三层(结构 / 副作用 / 可维护性) |

**定海神针:**

> `anti-pattern` 解决"代码怎么别写错",`forbidden-suggestions` 解决"方向怎么别再走回头路"。

---

## 写作守则

- `anti-patterns.md` 随 review 触发更新 — 发现 AI 重复触犯就补一条最小记录
- `forbidden-suggestions.md` 否决一个方案就追加 — 每条链接到对应 ADR
- `review-checklist.md` 季度复盘一次 — 根据"AI 失败档案"调整 checklist

---

## 与其他目录的关系

- 这一层和其他层有交叉是**正常的**(比如 anti-patterns 引用 03-components 规则)
- **冲突时,以其他层为准**(05-ai 是 AI 视角的提炼,不是源规则)

---

## 与 `02-architecture/decisions/` 的分工

- `decisions/` 写**完整 ADR**(Context / Decision / Consequences / Alternatives)
- `forbidden-suggestions.md` 写**简短禁令清单**("AI 不要再提这些",一行一个,链接回完整 ADR)

两者是**详 vs 简**的关系,不重复。

---

## AI 注意

- 提架构建议前,**必须**先读 `forbidden-suggestions.md`
- 提交代码前,**必须**走完 `review-checklist.md`
- 看到不熟悉的反模式,**先查** `anti-patterns.md`