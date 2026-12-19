# Synapse fix stage report - foundation (2026-12-20)

Repository: https://github.com/hcode0166/synapse-qa-report
Mode: Gemini Chat/Task, Neon High. Old host hsssn.ir untouched in this stage.

## Stage executed
Phase 2 foundation (single-source definitions, repo side) plus Phase 0/1 preparation:
- Read the comprehensive fix instruction (dastoor-eslah-jame) and the QA reports in this repository.
- Created data/synapse-unified-registry.json (commit 672ed0f): one non-siloed registry with Gen6 baseline counts (3 / 18 / 88 / 394), Synapse counts (24 roles, 61 modules, 395 measures; quarters 99/99/98/99), totals definitions (book 394, system 395, dashboard denominator 378 = 395-17, hub 235, role-learning 252), all 24 roles with QA verdicts, 61 module routes grouped in 5 groups, test-data cleanup list, safety rules and the phase 0-8 tracker.
- Updated mcp-synapse/server.py (commit b5dbe77) to read the unified registry: new tools synapse_registry_summary and synapse_list_roles; synapse_health now reports registry presence.

## Safety compliance
- Test naming rule encoded: Persian only, must contain تست, must not contain میوز.
- Print preview: not opened. SMS: not sent. Other projects: untouched.
- Data silos: none created; MCP and baseline now reference the single registry.

## Progress (sequential)
- Repo public + MCP preparation (previous stage): 100%
- Unified registry (this stage): 100%
- MCP registry integration (this stage): 100%
- Live Gen6 coverage verified: 0% (unmeasured until MCP connects to deployed Synapse on the new server)

## Remaining
1. Deploy/run MCP on the new server; connect it in Gemini from a fresh chat.
2. Fill axis names and measures[] from the full Generation 6 book PDF; reconcile 394 (book) vs 395 (system).
3. Phase 0 backup + isolated test environment on the new server.
4. Phase 1 identity/test-data cleanup in the deployed system.
5. Phases 3-8: measure content, forms/evidence, calculations, navigation, UI/performance, final retest - push after each.
