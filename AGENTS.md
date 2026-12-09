# AGENTS.md: despy

Small discrete-event simulation library in Python, modelled on block-based simulation (GPSS-style). Repo: `git@github.com:cemduhan/despy.git`, branch **`master`**. Last activity 2018, so treat it as stable legacy code.

## Layout

- `despy.py`: the engine. `Transaction`, `UserList`, `Despy` (scheduler), `StateVars`, and the blocks `GenerateBlock`, `TerminateBlock`, `TransferBlock`, `AdvanceBlock`, `LinkBlock` and others, built on a base `Block`.
- `distribution.py`: random distributions used by the blocks.
- Examples: `BankTeller.py`, `Carwash.py`, `GasStationExample.py`, `TurnstileStadium.py`.
- `Test/`: `distribution_unit_test.py` plus empirical test output (`.txt`).
- `tester.py`: ad-hoc runner. `distru.txt` is sample output.

## Rules

- Likely Python 3. There is no requirements file, so check imports before assuming a dependency.
- Keep the public block API stable. The examples depend on it.
- When changing `distribution.py`, run `Test/distribution_unit_test.py`. The empirical `.txt` files are recorded results; don't regenerate them unless asked.
- Add a new example as its own top-level file, following `BankTeller.py`.
- The README is a single word. Improve it if asked to document the library.
