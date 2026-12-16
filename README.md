# pi harness 课件

给非程序员出身、正在学 Agent Harness 的人做的可视化课程。每课一个动画网页，用生活比喻讲一个 pi 的机制；画面上同时标注代码里的真实名字（事件名、行号），方便对照 `pi` 仓库的 `packages/agent/src` 源码。程序员版 Mermaid 图解见下方[相关链接](#相关链接whitenote-公开帖)。

## 相关链接（WhiteNote 公开帖）

| 内容 | 链接 |
|---|---|
| 起点数据：pi 各模块代码量统计 | [如果你说的"核心"是 Agent 怎么循环干活](https://whitenote.goldierill.com/share/cmw5g2uit0030bbkmb1otq8se) |
| 第 0 篇：五轮带读计划 | [pi harness 带读计划](https://whitenote.goldierill.com/share/cmxqccfas00029wkmlikyo2l3) |
| 续课计划（6–10 课） | [pi harness 课件续课计划](https://whitenote.goldierill.com/share/cmxqkwbp200139wkmy00a9sx0) |
| 图解 1/4：分层地图（Mermaid） | [flowchart](https://whitenote.goldierill.com/share/cmxqcjbq100089wkmkmb7qnxm) |
| 图解 2/4：runLoop 双循环（Mermaid） | [flowchart](https://whitenote.goldierill.com/share/cmxqcjcaz00099wkm5jiik1h4) |
| 图解 3/4：一次 prompt 的完整时序（Mermaid） | [sequenceDiagram](https://whitenote.goldierill.com/share/cmxqcjd79000a9wkmbva3a0vl) |
| 图解 4/4：事件流即状态同步协议（Mermaid） | [flowchart](https://whitenote.goldierill.com/share/cmxqcjdud000b9wkm8f9g6xpn) |

## 打开方式

浏览器直接打开任意一课的 `index.html` 即可，不需要服务器：

```
lessons/01-event-lifecycle/index.html
```

## 课程目录

| 课 | 文件夹 | 比喻 | 讲什么 | 对应源码 | 状态 |
|---|---|---|---|---|---|
| 1 一次点单的旅行 | `lessons/01-event-lifecycle` | 餐厅点单 | 一条 prompt 的完整事件生命周期（agent_start → agent_end） | `agent-loop.ts` `runLoop` 172–330 | 完成 |
| 2 错误也是一条消息 | `lessons/02-error-as-message` | 主厨从不吼人 | StreamFn 契约：错误编码为 stopReason，不抛异常 | `types.ts` 27–37；`agent-loop.ts` 254–265；`agent.ts` 548–564 | 完成 |
| 3 一张领料单的关卡 | `lessons/03-tool-pipeline` | 领料要过安检 | 工具管线：查单 → 安检 → 干活 → 复核，任何结局都记一条 toolResult | `agent-loop.ts` 518–913 | 完成 |
| 4 谁在管账本 | `lessons/04-stateful-shell` | 大厅经理 | Agent 状态外壳：steering / follow-up 队列、isStreaming 归谁改 | `agent.ts` 151–628 | 完成 |
| 5 墙上的工具清单 | `lessons/05-transcript-and-proxy` | 菜单贴墙上 | 工具声明为什么放 transcript；StreamFn 走网络（SSE） | `agent-loop.ts` 342–372；`proxy.ts` | 完成 |

## 后续课程（计划中）

五课讲完 `packages/agent` 之后，不按代码量补模块，而是顺着一次请求往外走：模型接入层 `ai` → 会话与持久化 `coding-agent` → 可选的界面层 `tui`。`chord`、`durable`、包管理、provider 认证与计费暂不展开。

| 课 | 文件夹（预留） | 比喻 | 讲什么 | 对应源码 |
|---|---|---|---|---|
| 0 十五万行先看哪 | `lessons/00-repo-map` | 逛商场先看导览图 | 七个模块的分工与阅读顺序，哪些是 harness 核心、哪些可先跳过 | 全仓 `packages/*` |
| 6 后厨分口上菜 | `lessons/06-ai-streaming` | 多人分头报菜名 | `ai` 流式层：SSE 碎片、半截 JSON 拼工具参数、哪些错误值得重试 | `ai/src/utils/streaming-json.ts`；`utils/retry.ts`；`api/*` |
| 7 一本能倒带的流水账 | `lessons/07-session-persistence` | 记账本可翻回任意页 | 会话 JSONL、`SessionEntry`、恢复与分叉 | `coding-agent/src/core/session-manager.ts` |
| 8 本子写满了怎么办 | `lessons/08-compaction` | 笔记太多折成一页摘要 | 上下文压缩：何时触发、怎么估 token、压完丢什么保什么 | `core/compaction/compaction.ts`；`branch-summarization.ts` |
| 9 工具动手之前 | `lessons/09-tool-implementations` | 关卡里的工人 | 单个工具实现：截断、路径边界、写文件排队、扩展 hooks | `core/tools/*`；`core/extensions/runner.ts` |
| 10（可选）屏幕只是事件的投影 | `lessons/10-tui` | 后厨窗口的传菜屏 | `tui` 把 `AgentEvent` 变成组件与差分重绘 | `tui/src/*` |

路径相对 `packages/`。续课约定与前五课相同。

## 项目结构

```
assets/course.css      共享设计系统：配色、版式、控制条、按钮
lessons/NN-slug/       每课一个文件夹，index.html 自包含（只依赖 ../../assets/course.css）
```

## 约定

- 场景样式（SVG 角色、面板内容、动画）写在每页自己的 `<style>`；跨课复用的才进 `assets/course.css`。
- 控制条统一：说明文字在左（`#caption`），「上一步 / 下一步」在右（`#prev` / `#next` / `#stepinfo`），紧贴动画下方；到最后一步再点「下一步」回到第一步循环。
- 界面状态由「播到了第几步」唯一决定：回退 = 重放前 n 步，不做反向撤销。
- 面板里出现的代码名（`agent_start` 等）必须与真实源码一致，行号以 `packages/agent/src` 为准。

## License

MIT，见 [LICENSE](LICENSE)。
