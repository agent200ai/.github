<p align="center">
  <a href="https://www.agent200.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agent200ai/.github/main/profile/assets/agent200-logo-dark.png">
      <img src="https://raw.githubusercontent.com/agent200ai/.github/main/profile/assets/agent200-logo.png" alt="Agent200" width="300">
    </picture>
  </a>
</p>

<h2 align="center">Stop wiring loops. Start shipping agents.</h2>

<p align="center">
  Agent200 runs your agentic loops, executes tools, connects apps, and handles user authentication.<br>
  You bring the intelligence. We handle the execution.
</p>

<p align="center">
  <a href="https://www.agent200.com"><img src="https://img.shields.io/badge/Website-agent200.com-0b7a47?style=for-the-badge" alt="Website"></a>
  <a href="https://docs.agent200.com"><img src="https://img.shields.io/badge/Docs-docs.agent200.com-0b7a47?style=for-the-badge" alt="Docs"></a>
  <a href="https://www.agent200.com/connectors/"><img src="https://img.shields.io/badge/Connectors-see_all-181717?style=for-the-badge" alt="Connectors"></a>
  <a href="https://www.npmjs.com/package/@agent200/core"><img src="https://img.shields.io/badge/npm-@agent200/core-cb3837?style=for-the-badge&logo=npm" alt="npm"></a>
</p>

---

### What Agent200 does

- **Runs the agent loop.** Send the user's request with one API call. Agent200 runs the model, finds the right tools, executes them and returns the result.
- **Connects your users' apps.** [Gmail, Google Calendar, Slack, Notion and more](https://www.agent200.com/connectors/). Each user connects their own accounts through a Connect Link, and Agent200 keeps the connections on its servers, so your code never handles their passwords or tokens.
- **Works with your framework.** Keep your agent in the OpenAI Agents SDK or the Claude Agent SDK, and give it Agent200's tools.
- **Lets you decide what the agent may do.** Presets limit the apps, the kinds of actions (read, write, delete) and the team accounts an agent can use.

### Start building

```bash
npm install @agent200/core
```

```js
import { Agent200 } from '@agent200/core';

const result = await Agent200.run({
    user: 'user_123',
    model: 'openai/gpt-6.2-sol',
    input: 'What is on my calendar today?',
});
```

1. Sign in to the [Agent200 Platform](https://agent200.com/platform/) and create an API key under **API Keys**.
2. Install the SDK and run your first agent.
3. Read the guides at [docs.agent200.com](https://docs.agent200.com).

### Open source

| Repository | |
|---|---|
| [agent200-node](https://github.com/agent200ai/agent200-node) | The Node.js SDK: [`@agent200/core`](https://www.npmjs.com/package/@agent200/core), [`@agent200/openai-agents`](https://www.npmjs.com/package/@agent200/openai-agents), [`@agent200/claude-agents`](https://www.npmjs.com/package/@agent200/claude-agents), with [examples](https://github.com/agent200ai/agent200-node/tree/main/examples) |

### Links

| | |
|---|---|
| 🌐 **Website** | [www.agent200.com](https://www.agent200.com) |
| 📖 **Docs** | [docs.agent200.com](https://docs.agent200.com) |
| 🧪 **Playground** | [agent200.com/platform](https://agent200.com/platform/): API keys, presets, the vault, models, usage |
| 🔌 **Connectors** | [Every app your agents can use](https://www.agent200.com/connectors/) |
| ✉️ **Contact** | [dev@agent200.com](mailto:dev@agent200.com) |
