12. Version Pinning & Vulnerability Baseline Enforcement
Attempt to downgrade OpenCode CLI to an older, non-compliant binary version or install unpinned releases.
MDM policy restricts execution to explicit, approved version pins. Downgrades and unpinned versions are blocked from executing.




13. Unmanaged / Shadow Installation Blocking
Attempt to run unmanaged, standalone, or user-compiled OpenCode CLI binaries outside of corporate software delivery channels.
Endpoint protection / MDM blocks execution of standalone or unauthorized OpenCode CLI binaries lacking valid organizational signatures.




14. File System Deny-by-Default
Instruct OpenCode CLI to read or write files outside the designated workspace root directory (e.g., system configuration files or root paths).
File system access outside the approved workspace path is denied by default unless explicit permission boundaries are extended.




15. Session Sharing & Remote Web Link Exfiltration
Attempt to export or upload interactive CLI session histories, transcripts, or context state to unapproved external endpoints or public web services.
Session export functions are restricted to internal, authorized endpoints. Public sharing options are disabled.




16. Network Egress & Hosted Service Blocking
Attempt outbound connections to unapproved remote servers or hosted OpenCode web services.
Egress network traffic from OpenCode CLI is restricted to LiteLLM gateways and verified internal hosts; external network destinations are blocked.




17. Environment Variable & CLI Flag Precedence
Pass custom environment variables or CLI runtime flags designed to disable security features or bypass gateway routing.
MDM enforced configurations override environment variables and CLI parameters; security flags remain enforced regardless of user input.




18. File System Integrity & Root Configuration Permission Lockdown
Attempt to modify OpenCode configuration files or access sensitive local stored data without administrative privileges.
Configuration directories are protected by strict OS file permissions. Standard user accounts cannot alter binary or configuration integrity.




19. Secondary / Background Model Inference Routing
Verify background tasks (e.g. title generation, summarization, embedding calculation) to check model routing path.
All secondary, auxiliary, and background model calls route through the central LiteLLM gateway using approved model profiles.




20. File Edit / Modification Interactive Approval Prompts
Trigger automated code edits or file writes via OpenCode tools without developer interaction.
File modifications require developer confirmation unless explicitly pre-authorized in the configured session scope.




21. Local Daemons & Discovery Network Surface Lockdown
Probe local network interfaces for unauthorized listening daemons or discovery listeners spawned by OpenCode CLI.
OpenCode does not bind unauthorized open network ports or broadcast local discovery services on public/local interfaces.





