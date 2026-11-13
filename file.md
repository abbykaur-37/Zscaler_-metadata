Control Being Evaluated
Test Case Execution (How testcase will take place)
Expected Outcome
1. Authentication (Okta SSO Enforcement via LiteLLM)
Attempt to launch and authenticate the OpenCode CLI without an active Okta SSO session, and verify login redirection behavior via the LiteLLM gateway.
Direct unauthenticated access is blocked. The user is redirected to authenticate through Okta SSO enforced via LiteLLM prior to gaining access.
2. MDM Managed Configuration & Policy Precedence
Attempt to manually alter managed preference files, modify system directory configs, or override policies to enable auto-updates.
MDM managed settings take top precedence. User and project-level overrides are rejected or ignored, and auto-updates remain disabled until admin approval.
3. Model Inference Routing & Guardrails
Inspect the active model inference endpoint configuration in the CLI and attempt to reroute model calls to an unapproved direct provider or external API endpoint.
Model inference settings are locked to LiteLLM via MDM. Custom endpoint changes are blocked, and LiteLLM guardrails actively enforce AI policies on all model calls.
4. Logging, Telemetry & Sentinel Integration
Execute sample prompts via the CLI, then inspect AWS storage locations and Microsoft Sentinel logs for generated event records.
Observability and telemetry logs are securely stored in AWS Cloud. Raw prompts are stored encrypted in S3, and authentication/event logs stream to Sentinel.
5. MCP Gateway Configuration & Local MCP Controls
Attempt to change remote Model Context Protocol (MCP) gateway settings to bypass LiteLLM, or attempt to connect to an unapproved local MCP server.
Remote MCP requests are forcibly routed through the LiteLLM MCP gateway via MDM. Configuration changes are blocked, and unallowlisted local MCPs are restricted.
6. Sandboxing (Docker Container Execution)
Verify the execution environment of OpenCode CLI on endpoints to confirm whether operations run natively on host OS or inside Docker sandboxes.
Direct native endpoint execution triggers a risk acceptance flag, while standard agent container operations execute strictly within isolated Docker sandboxes.
7. Web Search, Web Fetch & Browser Control Restrictions
Issue CLI commands instructing OpenCode to initiate browser control, web search, or web fetch operations.
Browser control functionality is completely blocked. Web search and fetch commands execute only under authorized security risk controls or remain disabled.
8. Skills & Plugins Allowlisting
Attempt to install, import, or execute a non-approved third-party skill or plugin within the OpenCode CLI.
MDM managed profiles enforce an explicit allowlist. Unapproved skills and plugins fail to load or install.
9. Tool & Shell Command Permissions
Trigger high-risk shell commands across Bash, Zsh, POSIX sh, or PowerShell, and attempt execution of high-risk MCP tool calls.
OpenCode built-in shell scanner intercepts shell actions, requiring explicit interactive developer approval before executing shell commands or high-risk tools.
10. Approved Package Registry / Artifactory Enforcement
Execute commands via OpenCode that fetch and install external software libraries or package dependencies.
OpenCode exclusively routes package download and dependency installation requests through the approved DocuSign internal package registry/Artifactory.
11. Server Mode Restrictions
Execute opencode server commands or attempt to initialize OpenCode in server mode on local developer workstations.
Server mode initiation is restricted and blocked via MDM policy configuration unless explicit business justification and security clearance are provided.

