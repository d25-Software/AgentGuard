<div align="center">
  <!-- <img src="./assets/logo.png" alt="Project Logo" width="80" /> -->
  <!-- <img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/d778f8f7-dbdf-4647-a5a3-eba0fddb4c8e" /> -->



  <h1>AgentGuard</h1>
  <p><strong>Local replay, cost circuit-breaker, and chaos proxy for AI agents & MCP servers.</strong></p>

  <p>
    <a href="https://github.com/d25-Software/AgentGuard/stargazers"><img src="https://img.shields.io/github/stars/d25-Software/AgentGuard?style=flat-square" alt="Stars" /></a>
    <a href="https://www.npmjs.com/package/agentguard"><img src="https://img.shields.io/npm/v/agentguard?style=flat-square" alt="npm version" /></a>
    <a href="https://github.com/d25-Software/AgentGuard/blob/main/LICENSE"><img src="https://img.shields.io/github/license/d25-Software/AgentGuard?style=flat-square" alt="License" /></a>
    <a href="https://github.com/sponsors/dhirajkrjp"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=flat-square" alt="Sponsor" /></a>
  </p>

  <p>
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-key-features">Features</a> •
    <a href="#-chaos-testing">Chaos Testing</a> •
    <a href="#-sponsors">Sponsors</a>
  </p>
</div>

<br />

<!-- CRITICAL: Replace with a crisp 10-15 second looping GIF or MP4 showing an agent loop getting caught and replayed -->
<div align="center">
  <img src="./assets/demo.gif" alt="AgentGuard catching a runaway LLM loop and replaying traces offline" width="100%" />
</div>

<br />
  <img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/d54b60d5-228c-4b80-a787-8e440fcb8cd3" />

## Why AgentGuard?

Building AI agents is easy until an infinite tool-call loop burns **$40 in 3 minutes**, or a flaky MCP server returns malformed JSON in production.

**AgentGuard** sits between your app and your LLM/MCP providers with **zero code changes** and **no cloud account**:

* **Stop Runaway Bills:** Set a hard dollar or token ceiling (`--max-cost 0.50`) that kills looping agents instantly.
* **Deterministic Offline Replay:** Record every LLM completion and MCP tool response to local SQLite, then replay entire agent runs at **$0.00 API cost**.
* **Chaos Injection:** Simulate `429 Rate Limits`, timeouts, and corrupt tool payloads locally before your users hit them.

---

## ⚡ Quick Start

Start the proxy and local dashboard in one command (no installation required):

```bash
npx agentguard --max-cost 1.00
```
