# 给 AI 读的课件 JSON

这里把 `lessons/` 下的 11 节课（第 0–10 课）的说明文字整理成机器友好的 JSON，方便其他 AI 快速理解概念，不用解析动画 HTML。

## 先读哪个

1. **`ai/index.json`** — 课程总览。每课包含 `question`（本轮问题）、`summary`（机制总结）、`key_mechanisms`（带真实代码名的关键机制）、`self_test`、`source_files` 和指向详情 JSON 的 `ai_json`。只读这一个文件就能掌握全部概念。
2. **`ai/lessons/<slug>.json`** — 单课详情。需要某课完整的 9 步讲解时再打开。

## 单课 JSON 字段

| 字段 | 含义 |
|---|---|
| `schema` | `pi-harness-course-lesson/v1` |
| `lesson` / `slug` | 课号与文件夹名 |
| `title` / `metaphor` | 课名与生活比喻 |
| `question` | 这一课要回答的问题 |
| `summary` | 机制的简洁总结（AI 优先读这段） |
| `key_mechanisms` | 关键机制列表，含真实函数名、文件路径和行号 |
| `legend` | HTML 场景里「比喻标签 = 代码概念」的对照 |
| `steps` | 按页面「下一步」顺序的 9 步：`caption`、`log.code`、`log.gloss`、`board` |
| `self_test` | 页面末尾的自测题 |
| `source_note` / `source_code_refs` | 页面脚注里的源码引用 |
| `source_files` | 涉及的主要源码文件 |
| `html` / `ai_json` | 对应网页与自身路径（相对仓库根） |

## 生成来源与注意

- 内容由 `lessons/*/index.html` 整理而来，步骤顺序与网页一致。
- 行号对应生成时 `/root/Code/pi` 的源码版本；源码更新后行号可能漂移，以函数名为准再查。
- 说明里的所有代码名（`runLoop`、`shouldCompact`、`AgentSessionEvent` 等）都来自真实源码。
