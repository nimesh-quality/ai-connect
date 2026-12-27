# AI CONNECT — Bridge V1.0

The Universal Operating Layer for AI Agents. Pure standalone executable program + installable mobile PWA. No external service, no branding link, mock agents only.

## Run
```
python3 app.py
```
Open http://127.0.0.1:8850 — demo login: demo@aiconnect.local / demo1234
Install: Chrome/Edge Install, Android Add to Home Screen, iPhone Safari Share → Add to Home Screen. Offline after first load (http/https). `index.html` also runs alone.

## Exactly per blueprint
- 5 concepts: Context Vault, Agent Passport/Registry, Task Continuity/Handoff, Truth/Verification, Universal Translator (canonical task envelope + adapters at edges; MCP/A2A-ready structure)
- MVP 3 modules: Context Vault (versioned), Task Handoff Engine (Agent A → approval → Agent B), Trust & Audit (permissions, revoke, hash-chained audit, idempotency/retry)
- 10 screens: Dashboard, My Projects, Context Vault, Agent Registry, Task Manager, Handoff Centre, Permissions, Audit History, Verification, Settings
- Task envelope schema 1.0 exactly as blueprint §6.4; lifecycle Draft→Ready→Running→Review→Completed/Failed/Cancelled
- Data model §7.1, security §8 (least privilege, no external actions, untrusted output/prompt-injection note, cross-project denial), verification §9
- Demo §16: requirements review, Agent A analyst, Agent B reviewer, inspect sent/returned, revoke denial, timeline persists

## Tests
```
python3 test_app.py
```
AC-01 to AC-10 plus cross-project, failure/retry, audit validity, 10 screens, PWA files.

## Honest limits
Prototype with mock agents and synthetic data. No live provider/MCP/A2A connection, no hidden AI memory transfer (only user-approved context), no certification/compliance claim, local auth simulation — production needs managed secret store, TLS, PostgreSQL/object storage, security/legal review per blueprint §8/§17. Pricing/pilot figures in blueprint are hypotheses.
