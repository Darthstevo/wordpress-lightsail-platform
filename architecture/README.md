# Architecture Folder Notes

This folder contains architecture narrative documents used during planning and evolution:

- `current-state.md`
- `target-state.md`
- `design-decisions.md`

## Canonical diagrams

For current, maintained architecture visuals, use:

- Repository overview diagram: [`README.md#-how-it-works-visual`](../README.md#-how-it-works-visual)
- Detailed platform flow diagram: [`docs/PLATFORM_ARCHITECTURE.md#end-to-end-architecture-flow`](../docs/PLATFORM_ARCHITECTURE.md#end-to-end-architecture-flow)

## Quick visual

```mermaid
flowchart LR
	R[Platform Repo] --> W[Provision + Configure Workflow]
	W --> T[OpenTofu/Terraform]
	W --> A[Ansible]
	W --> O[Optional CDK Observability]

	T --> T1[Compute + Network + DNS/TLS]
	A --> A1[Runtime + Security Baseline]
	O --> O1[Metrics + Alerts + Canary]

	T1 --> P[WordPress Runtime Platform]
	A1 --> P
	O1 --> P

	P --> S[Service Endpoint<br/>example.com]
	APP[Separate Application Repo] -. content/themes/plugins .-> S
```
