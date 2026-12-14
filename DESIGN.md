# remote-terminal: design

Last updated: 2026-12-14

## 1. What it is
One idempotent root script (`setup-sudo.sh`) that installs and hardens what the phone terminal needs; see the wiki page `remote-terminal`.

## 2. Decision log

| Date | Type | Decision | Why |
|---|---|---|---|
| 2026-12-14 | Preventive | **Monthly architecture review** (due 2026-11-22, run late): pipeline-check v0.8.0 (the newest tag), local mode, report of 2026-12-14: 0 falhas, 0 avisos, 0 pulados; 2 proposals created as remote-terminal#2 (P2, no real run on a bare machine) and #3 (P3, key argument validated after hardening). Sandbox test strengthened (mutation check: 6 of 15 faults survived before, 0 after); README said private, now says public. Next review due 2027-01-14 | Monthly review standard (ADR-0013): the program measures, the skill judges. work.no-fake-proof: the stand-in test proves the script's logic only, so the real behaviour stays NOT proven until #2 |
| 2026-10-25 | Preventive | **Monthly architecture review**: pipeline-check v0.4.0, local mode, report of 2026-10-25: 0 falhas, 0 avisos, 1 pulado (protecao-de-branch); 1 proposal; proposals created as pipeline-check#4 | Monthly review standard (ADR-0013): the program measures, the skill judges |
| 2026-10-24 | Preventive | **First maintenance review**: report ok; no test can run the script without changing the laptop (`docs/TESTES-AUTOMATIZADOS.md`); proposals not yet created as issues: P2 test the script twice in a container, P3 install shellcheck locally (sudo) | Standard first review of a project that now has a gate |
| 2026-10-24 | Preventive | **Put under git on GitHub (private) with a gate and CI** (`pipeline-check`, local pre-push check) | Standard of Giovanni's systems: every project is a versioned GitHub repository. The folder had no history and no check at all |
