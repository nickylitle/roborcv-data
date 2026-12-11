# roborcv data: NHRL fights measured from video and audio

Hit physics, driving, failures and weapon speeds for robot-combat fights at NHRL, measured by
[roborcv](https://github.com/nickylitle/roborcv) from BrettZone's fight videos. Updated automatically
as new fights are processed.

**Last updated:** 2026-12-11 16:42 UTC. **Fights:** 2210 (3 lb: 1285, 12 lb: 571, 30 lb: 354). **Hits:** 20983.

## Start here

- [HOW_TO_USE.md](HOW_TO_USE.md): loading the files, the rules for reading the numbers, common questions.
- [COLUMNS.md](COLUMNS.md): every column of every file, with units.
- [FINDINGS.md](FINDINGS.md): what the data has shown so far.

The short version: every measured number has a 90% interval (`p5`, `p50`, `p95`); quote the interval.
Skip rows with `valid` 0, `not valid` in the notes, or `identity_p` above 0.05. `unresolved` means read
`p95` as an upper limit, not the change as zero.

## Files

| File | One row per | What |
|---|---|---|
| `fights.csv` | fight | event, weight, cage, robots, result, duration, cameras used |
| `robot_hits.csv` | robot per hit | velocity change (`dv`, and its x and y parts on the floor), impulse (N s), speed before and after, translational energy received (J), spin change (rad/s), launch height (m), each as p5/p50/p95 |
| `hits.csv` | hit | time, validity, identity probability, contact length, cameras, flags |
| `quantities.csv` | hit, robot and quantity | every quantity in long form, including weapon speed lost per hit (`weapon_A.*`, `weapon_B.*`) |
| `events.csv` | event | failures and fight events (weapon down, drive down, immobile, flip, launch, pin, fire...) with probability and which kinds of evidence support it |
| `weapons.csv` | weapon tone per fight | plateau frequency (Hz) and rpm-equivalent (60 x Hz; one cycle per turn assumed), seconds heard |
| `spinups.csv` | spin-up | time to 90% of plateau speed (p5/p50/p95) |
| `weapon_owners.csv` | tone and robot | probability that the tone is that robot's weapon (one fit across all fights) |
| `driving.csv` | robot per fight | speeds, acceleration, time driving at or away from the opponent, centre and wall time, hits driven into |
| `driving_hits.csv` | robot per hit | approach speed and geometry at each valid hit |
| `drive_side.csv` | robot per fight | intervals with one drive side down, read from the robot's path, and when it came back |

`files.json` lists row counts. Methods: the code repository's `README.md` and `docs/DESIGN.md`.

## Source and licence

Fight videos, results and robot names come from NHRL's BrettZone. This data is derived from them by
measurement; no video or commentary is included. The data is released under CC BY 4.0: use it freely,
credit "roborcv (github.com/nickylitle/roborcv), from NHRL BrettZone video".
