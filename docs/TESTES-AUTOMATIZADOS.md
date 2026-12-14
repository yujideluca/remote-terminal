# Automated bug-finding tests: remote-terminal

Last reviewed: dea026f 2026-12-14 (update mode; previous: 42253a0 2026-10-24)
Created by the skill `gerar-teste-automatizado` (create mode), updated in update mode on 2026-12-14.

## Analysis summary
One root-only Bash script (`setup-sudo.sh`) that configures OpenSSH (key only, one user, no root), Tailscale and tmux. It changes the system (sshd, apt, authorized keys), so it is never run as a test on the laptop. Since 2026-10-24 `tests/setup-sudo-sandbox.sh` runs it in a throwaway root (bubblewrap) with stand-ins for apt-get, curl, systemctl, sshd and tailscale; the gate (`tools/quality_gate.sh`) calls it. The test is a test of the script's logic only: the stand-ins only record calls, so nothing here proves that a real sshd, apt or Tailscale accept what the script does.

## Test matrix (tests/setup-sudo-sandbox.sh)
| Behaviour | Scenario | Expected (from the script's header and the wiki page, not from the code's output) | Level |
|---|---|---|---|
| Key validation | argument `not a key` | exit 1, no authorized_keys file | sandbox |
| Root check | run without root | prints `run with sudo`, exit non-zero | sandbox |
| Idempotence | two runs with a good key | second run exits 0, key present once | sandbox |
| Permissions | after a run | `.ssh` 700, `authorized_keys` 600 | sandbox |
| SSH hardening | after a run | drop-in holds all four lines: PasswordAuthentication no, KbdInteractiveAuthentication no, PermitRootLogin no, AllowUsers yuji (added 2026-12-14) | sandbox |
| Service order | after a run | `sshd -t` runs before `systemctl enable --now ssh` and `restart ssh` (added 2026-12-14) | sandbox |
| Tailscale | after a run | `tailscaled` enabled, `tailscale up` run (added 2026-12-14) | sandbox |
| Packages | after a run | `apt-get install -y openssh-server tailscale tmux` | sandbox |

Run: `bash tests/setup-sudo-sandbox.sh` (or the whole gate: `tools/quality_gate.sh`). The test exits 0 with "bwrap not installed (skipped)" when bubblewrap is missing, so a gate without bubblewrap proves nothing about the script.

## Results (observed, 2026-12-14, on the laptop)
Gate green (syntax of 5 scripts, shellcheck `-S warning`, sandbox test). Mutation check, 15 planted faults in a scratch copy of `setup-sudo.sh`, each run against the sandbox test: with the 2026-10-24 test 6 survived (drop of `KbdInteractiveAuthentication no`, of `PermitRootLogin no`, of `sshd -t`, of `systemctl enable --now ssh`, of `systemctl restart ssh`, of `tailscale up`); with the added assertions all 15 are caught (killed), one extra mutant (`sshd -t` moved after the restart) also caught. Not counted: equivalent mutants (none identified).

## Defects found
1. Ordering (observed in the sandbox with stand-ins, hypothesis for a real machine): a bad key argument is rejected only at the key step, after the packages were installed, the SSH drop-in written (passwords off) and ssh restarted. Exit code is 1 and no key is installed, but the machine is left hardened with no key. Impact: a mistyped key argument on a fresh machine locks out remote login until the script is run again with a good key. Proposed change (not made, it changes the installer): validate the argument before the first system change. Tracked as an issue.

## Limitations and residual risks
- Real behaviour is NOT proven: real apt install, real sshd accepting the drop-in (`sshd -t` is a stand-in), real Tailscale login, the Ubuntu codename in the Tailscale repo URL (`resolute`, tied to the laptop's release), a second run on a machine that already has the packages. Needs a throwaway machine (container with systemd or a VM) and a blocking CI job; tracked as an issue.
- The sandbox test skips silently without bubblewrap. Observed: on CI run 49334604091 (2026-12-14) it ran and passed ("setup-sudo sandbox test ok"), so CI has bubblewrap today; nothing makes a future runner without it fail.

## Recommendations
1. Real run of the script twice on a throwaway Ubuntu machine in CI (assert sshd configuration with the real `sshd -T`, `authorized_keys`, idempotence).
2. Make the sandbox test fail, not skip, in CI when bubblewrap is missing.
3. Validate the key argument before touching the system.
