# Copilot guidance

This is the Home repository and it owns the backlog. Follow the root `AGENTS.md`; its **Other Repos** section lists the implementation repositories and how to locate a checkout. Keep Stories, Task sub-issues, labels, and dependencies here. Implementation repositories provide read-only context for clarification.

- In Copilot cloud agent sessions, look for implementation checkouts in `.copilot-context/<repo>/`. The Clarify Backlog and Plan Backlog workflows fetch their own context into `.workflow-context/<repo>/`; they run separately from Copilot Setup Steps.
- Cite the relevant repository and paths when a question depends on existing code. Ask a focused question if the available evidence is incomplete or conflicting. If no checkouts are configured, use only the backlog and files available in this repository.
- Do not edit the implementation checkouts, run their setup scripts, or commit their contents to the backlog. Graphify is installed for navigation; use local inspection unless maintainers have approved any processing that sends implementation code outside the runner.
