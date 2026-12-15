# Soloom Design Skills

[简体中文](README.zh-CN.md) · [Explore Soloom](https://www.soloom.ai/) · [Connect your AI assistant](https://www.soloom.ai/docs/mcp)

Use screens and user flows from shipped apps and websites to decide what to build. This [agent skill](skills/soloom-design/SKILL.md) helps designers, product managers and engineers work from the same references, from the first screen comparison to a testable implementation.

Explore [Blank Street on iOS](https://www.soloom.ai/apps/blank-street) or [Stripe on the web](https://www.soloom.ai/sites/stripe) in your browser. You can browse public examples before connecting an AI assistant.

## Try it with your team

Imagine you're adding a plan selector to a SaaS website. Start with the design question, then carry the same source links into the product spec and implementation. Paste any of these prompts into a connected assistant.

| Role | Prompt |
| --- | --- |
| Designer | Find two live products in Soloom with web pricing screens. Compare how they show the billing period, total cost and primary action. Link each screen and sketch a layout for a narrow viewport. |
| Product manager | Trace the path from plan selection to confirmation for those products. Where can users change plans? Separate observed steps from gaps and propose acceptance criteria for our checkout. |
| Engineer | Retrieve Stripe’s Web UI Skills as design.md if available. Map spacing and type to our existing tokens, then build an accessible plan selector and test keyboard navigation. |

For example, a proposed acceptance test might be **When I switch from monthly to annual billing, the amount due today updates before I confirm.** Verify that decision against your own billing rules.

## Set up the skill

1. Connect [Soloom MCP](https://www.soloom.ai/docs/mcp) with a Soloom Pro account. Approve read-only access in the browser. For Codex, run the first command and use the second if authorization doesn't start automatically.

   ```sh
   codex mcp add soloom --url https://www.soloom.ai/mcp
   codex mcp login soloom --scopes library:read
   ```

2. From the root of this checkout, copy the skill into your personal Codex skills directory.

   ```sh
   mkdir -p ~/.agents/skills
   cp -R skills/soloom-design ~/.agents/skills/
   ```

3. Start a new session and try `$soloom-design Find two iOS onboarding flows and compare when each asks for an account. Include source links.`

For Cursor, Claude Code or Claude Desktop, follow the [client setup guide](https://www.soloom.ai/docs/mcp). The prompts also work with MCP alone.

## What the skill can read

The skill tells an agent how to research a UI. [Soloom UI Skills](https://www.soloom.ai/design-skills) are product-specific design guides available for selected products. Web guides use web sources. iOS sources support iOS, SwiftUI, Android and React Native outputs. Android and React Native guidance is derived from iOS.

If a guide is missing, the agent reports visible patterns and flags estimates. Keep source page links in your spec. Media URLs expire after 15 minutes. This repository contains instructions and examples only. Product assets and source code remain with their respective owners.
