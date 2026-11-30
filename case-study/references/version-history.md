# Older versions · rebuild, screenshot, compare

**Purpose:** turn a project's Git history into visual before/after evidence (iterations, rejected variants, bug → fix) when contemporaneous screenshots are missing. Added on Lucas's request, 30 Nov 2026.

## When

- **Only on request or after agreement with Lucas.** Propose it when a log entry or case-study chapter lacks a before image ("Vorher-Bild fehlt"), naming the commits and the expected cost (one build per version, a few minutes each). Do not run it silently from the daily monitor.
- Only for approved project roots (see `project-log.md`). ApartScan: `~/TEMP/ApartScan/ApartScan`.

## What Git can and cannot give

- Every **commit** is a complete snapshot and can be rebuilt. Uncommitted intermediate states between commits are gone; say so instead of reconstructing them.
- Old states may no longer build (new Xcode/SDK, removed dependencies) or may show different demo data and launch arguments. Record failures as such; do not patch old code into a "fixed" past version and present it as original.
- Code, not data: user data on the simulator belongs to the current app. Old versions run with their own demo data.

## How (iOS app, safe for parallel agents)

1. **Pick commits** from `git log --oneline --date=short`, the project log and commit titles. One pair per claim: the commit before the change and the commit that made it. Write the hashes into the plan before building.
2. **Never check out in the working repo.** Create a separate read-only copy: `git worktree add --detach /private/tmp/<project>-v-<hash> <hash>`. This leaves the live folder, other agents' uncommitted work and the current branch untouched.
3. **Build in its own DerivedData** and on the Claude simulator only (ApartScan: "ApartScan Claude Screens", 5BEEAE52…), never on another agent's simulator. Use the version's own debug launch arguments (read its `ContentView.swift`) or a temporary UI test copied into the worktree, never committed.
4. **Same frame for every version:** same simulator model, status bar override (`xcrun simctl status_bar <UDID> override --time 9:41`), same screen, same detent, same gesture. Change only the version.
5. **Save immediately** into the project's process folder with the project naming scheme and the commit in the name, e.g. `26.11.30_2330_wand_leitungsdetails_v-0a2ef69-vorher.png`. Never leave evidence only in a scratchpad or `/tmp` (macOS clears it). Never overwrite existing images.
6. **Compare:** put pairs side by side (same scale), check that only the claimed difference changed, and write one line on what is visible.
7. **Clean up the copy:** `git worktree remove /private/tmp/<project>-v-<hash>` (the images stay in the process folder).
8. **Log it:** append to the project log with `Corrects:`/`Ergänzt:` where it fills a gap. Evidence status `observed (rebuilt from <hash> on <date>)`, never as if the screenshot had been taken back then.

## For Lucas (manual)

- Quick look at what changed: GitHub → repository → Commits, or `git log` in Terminal. Shows code, not the app.
- Seeing an old app state: ask the agent to rebuild commit X as above, or open the worktree folder's `.xcodeproj` in Xcode and run it with Cmd+R on a free simulator.
