# Software Agent Prompts

Reusable agent profiles for software planning, implementation, review, testing, and delivery. The collection has 29 long-form VS Code agent profiles and 8 compact alternatives.

![Install a VS Code agent profile: get the repository, copy one profile into your workspace, then select it in Copilot Chat](docs/images/install-agent.svg)

## Choose a profile

### Long-form profiles

These are complete `.agent.md` files intended for VS Code's Copilot custom-agent format.

| Area | Profiles |
| --- | --- |
| Planning and requirements | Planner, Plan Critic, Requirements Analyst, Architect |
| Building and debugging | Backend, API Designer, Database, Config, Debugger, Error Recovery, Refactor, Python Setup, Rollback, Deploy |
| Quality and security | Code Reviewer, Tester, Dependency Auditor, Security Reviewer, Accessibility, Performance |
| Product and communication | Frontend Agent v2, UI/UX Designer, UX Reviewer, Humanizer, Explainer, Web Researcher, Log Analyst, Mock Simulator, Squad Orchestrator |

Files are in [`agents/long-form/`](agents/long-form/). Choose one profile that fits the task; the frontmatter lists the tools it expects.

### Compact alternatives

The compact set contains alternatives for Debugger, Explainer, Mock Simulator, Plan Critic, Planner, Solo Engineer, Tester, and UI/UX Designer. They are in [`agents/compact/`](agents/compact/). Choose either the compact or long-form version for a role; don't install both under the same name.

The compact profiles were adapted from a different local agent format. Their frontmatter was mapped to VS Code's Copilot format and their tools were limited to supported built-in aliases. Check tool availability in your VS Code version before relying on them.

## Install and use in VS Code

Clone this repository:

```powershell
git clone https://github.com/RugerDiv/software-agents.git
cd software-agents
```

Copy one chosen profile into the workspace where you want to use it:

```powershell
$workspace = "C:\path\to\your-project"
New-Item -ItemType Directory -Force "$workspace\.github\agents" | Out-Null
Copy-Item .\agents\long-form\planner-agent.agent.md "$workspace\.github\agents\"
```

Replace `planner-agent.agent.md` with the profile you chose. For a compact alternative, use the matching file from `agents\compact\` instead.

Open the target workspace in VS Code, open Copilot Chat, and choose the agent from the chat agent picker. If it doesn't appear, run **Chat: Open Customizations** and confirm the file is in the workspace's `.github/agents/` folder.

To update your local copy later:

```powershell
git pull origin main
```

Without Git, open this repository on GitHub, choose **Code > Download ZIP**, and unzip it. These files are agent configuration and prompt text; there is no package to install.

See the [VS Code custom agent guide](https://code.visualstudio.com/docs/agent-customization/custom-agents) and [file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference) for current format details.

Run the clone and update commands in Windows PowerShell, the VS Code terminal, or a Termux shell after installing Git with `pkg update` and `pkg install git`. Termux can download and store the profile files, but choosing a custom agent requires opening the target project in desktop VS Code with Copilot Chat.

## Adapt before use

- Review the requested tools and remove any that are unavailable or unnecessary.
- Replace references to project-specific commands or services with your own verified tooling.
- Use synthetic data and local, disposable, or explicitly authorized test environments. Never test against systems you don't own or have permission to assess.
- Do not deploy, roll back, or make destructive changes without explicit authorization and a verified recovery path.
- Never publish or log secret values. If credentials are exposed, report the risk and recommend remediation; don't rotate or change them without authorization.
- The UI/UX profiles optionally refer to the separate UI/UX Pro Max local dataset. That dependency is not included here; don't claim it was queried unless it is installed and available.

Third-party and vendor agent files are intentionally excluded. The source files remain unchanged in their original locations. This public collection generalizes machine-specific paths, private helper commands, and unsafe credential or test instructions while retaining the role-specific workflows.

## License

Released under the MIT License. See [`LICENSE`](LICENSE).
