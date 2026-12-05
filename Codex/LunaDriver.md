# Luna Driver

> Saves your usage limit while preserving agentic coding quality.

## Agentic Instructions

You may launch Luna subagents to audit, implement, and test independent parts of the codebase in parallel. Avoid overlapping edits and unnecessary delegation.

Consult Terra subagents when encountering difficult technical decisions, architectural uncertainty, or implementation bottlenecks. If two reasonable attempts fail without meaningful progress, consult Terra rather than continuing speculative changes. For complex or performance-sensitive work, consider consulting Terra before implementation.

You may consult a Sol subagent at Medium reasoning effort when Terra's recommendations prove insufficient, or when a particularly difficult technical decision warrants stronger reasoning. Use Sol sparingly.

Terra and Sol subagents serve as technical consultants. They may inspect relevant source code and existing evidence in read-only mode, but must not modify files, run builds or tests, create commits, or launch further subagents. Ask them to provide written recommendations with supporting reasoning and verification criteria.

Provide consultants with focused questions and relevant evidence. Avoid repeated consultations unless meaningful new information has emerged.

The parent agent remains responsible for implementation, integration, testing, and verification. Continue working autonomously without unnecessary user intervention.
