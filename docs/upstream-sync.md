# Upstream synchronization

The daily **Upstream sync** GitHub workflow watches `irusanov/SMUDebugTool:master`.
It can also be run manually from Actions. No personal token is required. Repository
defaults remain read-only; only the sync job receives branch/PR/issue/dispatch permissions.
GitHub's “Allow GitHub Actions to create and approve pull requests” repository setting
must be enabled for PR creation. The bot never approves or merges its own PRs.

If upstream is already an ancestor of master, the run exits without a PR or notification.
Otherwise the bot merges into `automation/upstream-sync`, opens/updates one PR, and
explicitly dispatches CI on that branch. A normal push preserves concurrent reviewer
edits. No force-push, automatic master merge, version bump, tag or release occurs.

Conflicts create/update one issue with the pending commit list and affected files.
The remote branch is not changed on conflict. Resolve the listed files on the open
automation PR, or create a normal integration PR if no automation branch was published.
An unmerged automation branch without an open PR is retained for manual review rather
than overwritten or silently reopening rejected work. Merge a reviewed integration PR
to acknowledge adapted changes; the next run resumes from the resulting ancestry.

Review source pins, driver changes, workflow/project files and tuning semantics even
when compilation succeeds. The application uses a compatibility project and different
core-library location from upstream, so Git merges cannot decide those adaptations.
Tests cover Git merge planning in temporary local repositories; normal CI covers the
resulting application. Hardware behavior remains a separate validation item.

## Reconciliation through fdac4ff

GitHub showed five commits behind because earlier releases adapted their code without
merging their ancestry. A deliberate `ours` strategy merge records the reviewed upstream
tip `fdac4ff33784a07e816bea78f2026508a9eeacc4` while retaining the tested application tree.
It does not claim that each upstream implementation was copied verbatim:

| Commit | Disposition in this fork |
| --- | --- |
| `18e50f0` CCD sizing | Superseded by dynamic CCD/core blocks, content-sized action rows and DPI-aware layouts. Retain our labels and controls instead of copying designer coordinates. |
| `7066cc8` binary core update | Superseded by the pinned, source-built core introduced in v1.48.0. No opaque binary downgrade. |
| `2c55d18` source core, APOB, driver lifecycle and editing UI | Source integration and validated physical target maps adapted in v1.48.0. Explicit owned-driver maintenance intentionally replaces automatic cleanup and notification helpers. Existing CO/CS edit controls and profile workflow are retained instead of upstream baseline/reset visuals. |
| `3c1cd0f` version bump | Superseded by this fork's v1.48.x version sequence. |
| `fdac4ff` Zen 5 P-states and VID | Frequency layout adapted in v1.47.3; separate VID editor in v1.48.0. Per-processor fresh reads, preserved unrelated bits and verified writes replace upstream's combined editor/broadcast behavior. |

References: [upstream tip](https://github.com/irusanov/SMUDebugTool/commit/fdac4ff33784a07e816bea78f2026508a9eeacc4),
[implementation notes](remaining-updates-implementation.md),
[GitHub token event behavior](https://docs.github.com/en/actions/concepts/security/github_token).

## Reconciliation through 74a5f27

Upstream v1.44 and v1.45 (20 commits) conflicted with this fork in 13 files, mostly
`SettingsForm` designer layout. A deliberate `ours` strategy merge records the reviewed
upstream tip `74a5f2776ae5b3a354055fc142005f618746f403` and keeps this fork's tested tree.
The fixes marked *Ported* below were adapted in follow-up commits on the same integration branch.
Items marked *Not adopted* are deliberate choices, not oversights. They can be revisited as
separate feature work.

| Commit | Disposition in this fork |
| --- | --- |
| `db60c38` Update packages | Not adopted. This fork uses `PackageReference` with its own pinned versions (`dependencies.lock.json`), not `packages.config`. |
| `88c064e`, `158b5ca` Scheduled task rework | Not adopted. The startup/profile apply flow was redesigned here (profiles, guided CO optimizer). Upstream's task and notification rework targets its own UI. |
| `6f3661e`, `284bb7f`, `ad13ef8` Version bumps | Superseded by this fork's version sequence. |
| `30e3c49` PBO limits, InpOut check, notifications, core bump | Not adopted for now. PBO limit editing and the InpOut usage check are candidate features. They need their own hardware validation against the pinned core (`3bb1dad`). The upstream core submodule bump does not apply: this fork builds `vendor/ZenStates-Core` from source at its own pin. |
| `49da970`, `9a336e8`, `46f2ee0` Themes, tab colours, log-panel toggle | Not adopted. The theming system (`Theming/*`) would restyle every form and conflicts with this fork's DPI-aware layouts. It is a candidate for a separate UI project. |
| `ae21c80` BCLK info in P-states tab | Not adopted for now. This is a candidate small feature, adaptable to the fork's frequency layout. |
| `5e4828b` Manual OC replaces PROCHOT checkbox | Not adopted. It changes tuning semantics and needs hardware validation first. |
| `85742ea` SMU mailbox scan, splash screen | **Ported (scan).** The scan now reads the region once, probes only registers that look like a mailbox, holds the lock across each probe, restores registers that do not answer, and stops if the RSMU stops answering. The old scan wrote `0xFF` to every register. This port follows this fork's `Hardware.Locked` rule and never holds the lock across `Invoke`. Raphael and Granite Ridge now scan every dword with offset `0x3C`, because their RSMU message register is not 8-byte aligned. Splash screen not adopted. |
| `978070c` Debug report generator | Not adopted. This fork has its own export and report path. |
| `0d3d6b8`, `5175ee3` DPI scaling fixes | Superseded. This fork already declares per-monitor v2 DPI in `app.config`, sizes dynamic controls from DPI, and creates no GDI+ objects before WinForms starts. That early GDI+ use, from upstream's splash screen and theme statics, is what upstream's manifest `dpiAware` change works around. |
| `4fc7980` System info layout | Not adopted. It is designer layout for upstream's form. |
| `63ffcf0` PM table monitor resize | Not applicable. It fixes resizing under upstream's `ThemedForm`, which this fork does not use. |
| `28336d3` Screenshot | Not adopted. It shows upstream's themed UI. |
| `74a5f27` SMU command limit `0xFFF` | **Ported.** The command field accepts up to `0xFFF`. The value already reaches `SendSmuCommand` unmasked. |

Hardware validation still outstanding: run the SMU scan on at least one Zen 2/3 desktop
part and one Raphael or Granite Ridge part. Confirm that it finds the known RSMU/MP1
mailboxes and that the SMU still answers afterwards.

References: [upstream tip](https://github.com/irusanov/SMUDebugTool/commit/74a5f2776ae5b3a354055fc142005f618746f403).
