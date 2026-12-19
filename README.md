# Flight Radar releases

Signed firmware files for the Flight Radar desk radar. Radars check here once a day and install a newer build for their model.

- Each release has `ota-<model>.bin` and `ota-<model>.json` per board.
- A radar installs a file only if its signature checks against the key built into its firmware. A changed file is refused.
- The source code is not in this repo.
