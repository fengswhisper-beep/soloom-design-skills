# Soloom Design Skills

[English](README.md) · [浏览 Soloom](https://www.soloom.ai/) · [连接 AI 助手](https://www.soloom.ai/docs/mcp)

用真实上线的 App 和网站做设计参考。通过这份 [Agent Skill](skills/soloom-design/SKILL.md)，设计师可以比较界面，产品经理可以梳理用户流程，工程师可以把已发布的设计规范用到自己的项目里。三个人引用同一组页面，交接时就能说清楚每个决定的依据。

先在浏览器里看看 [Blank Street 的 iOS 界面](https://www.soloom.ai/apps/blank-street) 和 [Stripe 的网站设计](https://www.soloom.ai/sites/stripe)。浏览公开案例无需先连接 AI 助手。

## 用一个需求试试

假设团队正在为 SaaS 网站设计套餐选择页。连接 Soloom 后，可以在同一段对话里依次发送下面三个提示词。

| 角色 | 可以直接复制的提示词 |
| --- | --- |
| 设计师 | 在 Soloom 找两个已上线网站的定价页，比较它们如何展示计费周期、总价和主按钮。附上页面来源，给出适合窄屏的布局草图。 |
| 产品经理 | 追踪这两个产品从选择套餐到确认的流程。用户在哪一步能改选套餐？标出已观察到的步骤和缺失信息，再为我们的结账流程写验收标准。 |
| 工程师 | 如果有 Stripe 的 Web UI Skills，读取其 design.md，把字号和间距映射到项目现有的设计变量。实现可用键盘操作的套餐选择器，并测试焦点顺序。 |

例如，团队可以提出一条验收标准——**用户从月付切换至年付时，在点击确认前就能看到更新后的当日应付金额。** 具体金额和展示逻辑需要结合自己的计费规则确认。

## 在 Codex 中使用

1. 使用 Soloom Pro 账号连接 [Soloom MCP](https://www.soloom.ai/docs/mcp)，在浏览器中批准只读访问。先执行第一条命令。若未自动弹出授权页，再执行第二条。

   ```sh
   codex mcp add soloom --url https://www.soloom.ai/mcp
   codex mcp login soloom --scopes library:read
   ```

2. 下载或克隆仓库，在仓库根目录运行以下命令，将 Skill 安装到个人目录。

   ```sh
   mkdir -p ~/.agents/skills
   cp -R skills/soloom-design ~/.agents/skills/
   ```

3. 新开一个会话，输入 `$soloom-design 找两个 iOS 新手引导流程，比较它们何时要求用户注册，并附上来源链接。`

Cursor、Claude Code 和 Claude Desktop 用户可以按[客户端指南](https://www.soloom.ai/docs/mcp)连接。只配置 MCP 也可以使用表格里的提示词。

## 能获取哪些资料

本仓库的 Skill 告诉 AI 如何检索、比较和引用资料。[Soloom UI Skills](https://www.soloom.ai/design-skills) 则是针对具体产品发布的设计规范，部分产品可读取 Markdown 格式的 design.md。Web 规范来自网站，iOS 资料可用于 iOS、SwiftUI、Android 和 React Native，其中后两者由 iOS 资料推导。

如果没有已发布的规范，助手会注明缺失项，并区分界面观察和估算值。媒体链接 15 分钟后过期，建议在需求文档中保留来源页面链接。仓库仅包含使用说明和示例，第三方产品素材和源码归各自权利人所有。
