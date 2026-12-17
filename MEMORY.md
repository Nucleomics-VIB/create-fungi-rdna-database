# MEMORY

## Now / Next

* Issue Pilot Work session runs on Nucleomics-VIB/create-fungi-rdna-database#2: another session does not continue it. **Done** (2026-12-17): PR #3 merged on SP's OK. Bot'Thom Code risks, 2 MEDIUM Findings (shellcheck SC1073 + SC1072) on `scripts/commands_ori.sh:25`: the NCBI key placeholder is now quoted, so the file parses. Check: `shellcheck -S error scripts/commands_ori.sh` exits 0. No steps after the merge, so no follow-up issue.

## Durable reference

* The repo has no CI workflow and no test folder: a pull request has no checks.
* `scripts/commands_ori.sh` is the old copy of the commands; `scripts/commands.sh` is the current one. Both keep 2 LOW shellcheck warnings (SC2044, SC2046) on the `for fasta in $(find ...)` loop.
