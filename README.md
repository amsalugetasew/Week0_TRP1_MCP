# Week0_TRP1_MCP
My first AI Agentic Project
# MCP Setup Challenge Documentation

## Overview
This repository documents the setup and configuration of MCP (Model Context Protocol) servers for VS Code and Cursor, as part of the TRP 1 MCP Setup Challenge. The goal was to configure my coding environment to work with Tenx MCP servers and AI agent assistants, including establishing rules for agent behavior.

---

## 1. VS Code Setup

### Steps Completed
1. Updated VS Code to the latest version to ensure compatibility with Copilot Chat and MCP.
2. Installed two GitHub Copilot extensions:
   - GitHub Copilot
   - GitHub Copilot Chat
3. Created `.github/copilot-instructions.md` to define rules for the AI agent.
4. Configured MCP server:
   - Created `.vscode/mcp.json`
   - Added Tenx MCP server with URL, name `tenxfeedbackanalytics`, and authentication headers.
5. Verified connection:
   - Opened Copilot Chat in Agent mode
   - Confirmed tools available to the agent
   - Tested basic prompts to ensure MCP server logs interactions

### Observations
- Enabling the MCP server and connecting via GitHub authentication allowed Copilot Chat to access the full set of tools.
- Rules defined in `copilot-instructions.md` effectively guided the agent's responses.

---

## 2. Cursor Setup

### Steps Completed
1. Updated Cursor to the latest version.
2. Created `.cursor/rules/agent.mdc` to define agent behavior rules.
3. Created `.cursor/mcp.json` and inserted Tenx MCP server configuration:
   - Substituted `"X-Device"` with the current operating system.
   - Added authorization headers as provided.
4. Enabled the MCP server and clicked the **Connect** button.
5. Authenticated via GitHub and confirmed the server connection.
6. Opened Cursor Agent mode and verified the available tools.

---

## 3. AI Agent Rules Configuration

Rules files were created for both VS Code and Cursor to control agent behavior:

- **Response style**: Clear, concise, and complete explanations; include code comments; summarize before presenting solutions.
- **Coding conventions**: camelCase variable/function names, descriptive names, consistent formatting.
- **Task decomposition**: Break tasks into manageable steps; confirm understanding before implementing code.
- **Iteration & learning**: Ask clarifying questions if instructions are ambiguous; suggest improvements; adapt based on previous interactions.

---

## 4. What Worked

- MCP server connections were successfully established in both VS Code and Cursor.
- Copilot Chat and Cursor Agent responded according to the rules defined.
- Agent tool access confirmed via the tools panel in Agent mode.
- Authentication through GitHub worked smoothly and enabled logging of interactions.

---

## 5. Challenges and Troubleshooting

- Initial VS Code version was outdated — Copilot Chat failed until updated.
- Copilot Chat and Cursor required exact folder/file paths (`.github/copilot-instructions.md` and `.cursor/mcp.json`).
- JSON formatting mistakes caused temporary connection failures — corrected by validating the structure.

---

## 6. Insights Gained

- Proper folder structure and configuration files are critical for MCP integration.
- Rules files strongly influence AI agent behavior, alignment with coding standards, and interaction style.
- Iterative testing and careful verification of connections ensure agents behave as intended.
- Understanding the difference between **agent client (VS Code / Cursor)** and **MCP server (Tenx)** is key for AI orchestration.

---

## 7. Repository Structure

