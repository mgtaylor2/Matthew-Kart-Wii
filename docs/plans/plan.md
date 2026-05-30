# Matthew Kart Wii — two-repo fork plan + character-name feature

## Execution plan (what I'll do on approval)

**Decisions locked in:** two **forks** under `github.com/mgtaylor2` (authed, `repo`+`workflow` scopes confirmed):
- **Repo 1 — `Matthew-Kart-Wii`** ← fork of `insanekartwii/Insane-Kart-Wii`. Primary. Already has the alt-character
  layering, so this is where we add the **dynamic name hook** (the achievable near-term feature).
- **Repo 2 — `Matthew-Kart-Wii-Pulsar`** ← fork of `MelgMKW/Pulsar`. Clean permissive base for building an
  alt-character + name system from scratch over time (longer arc).

*(Repo names are adjustable.)*

### Parallelization
Yes — two background subagents, one per repo, since the work is independent:
- **Agent A (Repo 1):** fork + clone IKW, scaffold the name-hook feature (details below), get it compiling if the
  CodeWarrior toolchain is present.
- **Agent B (Repo 2):** fork + clone base Pulsar, do a clean baseline `Code.pul` build, scaffold an alt-character
  layering port (`CharacterLayers`-equivalent) as the foundation the name feature will later sit on.

### Steps
1. `gh repo fork insanekartwii/Insane-Kart-Wii --fork-name Matthew-Kart-Wii --clone` into a chosen workspace dir
   (proposed: `C:\Users\Matthew Taylor\MatthewKartWii\`).
2. `gh repo fork MelgMKW/Pulsar --fork-name Matthew-Kart-Wii-Pulsar --clone` into the same workspace dir.
3. **Persist this plan into each repo first (so it survives a context clear).** Write this full plan to
   `docs/plans/plan.md` in **both** repos and commit it as the first commit (e.g. "docs: add Matthew Kart Wii plan").
   After this we can clear context, re-read `docs/plans/plan.md`, and resume implementation from there.
4. **Repo 1 — name hook (Route B):** add a new `CharacterNames.cpp` modeled on `CharacterLayers.cpp` that:
   - reads the *same* `Settings::Mgr::Get().GetSettingValue(SETTINGSPAGE_CHARACTERS_x, SETTINGS_<CHAR>)` the model
     swap already uses, and
   - hooks the name-display sites to substitute a custom BMG message ID when the layer ≠ 0.
   - Hook sites (same list IKW's icon "Fix" patches already enumerate): **CSS name text, NameTag, Team Preview,
     Results (`FillName`), Award.** Reusable game symbols: `SetTextBoxMessage` `0x8063dcbc`,
     `SetMessage` `0x8063ddb4`, `BMGHolder::GetMsgId` `0x805f8c88`, `Pages::CharacterSelect`,
     `CtrlMenuCharacterSelect::buttonIdToCharacterId` `0x808a7de0`.
   - Add the custom name strings to the distribution BMG (new message IDs).
   - **Milestone 1 = CSS name follows the dropdown for one character (Mario)**; then fan out to the other sites and
     all 24 slots.
5. **Repo 2 — clean base:** baseline build, then begin the layering port so it reaches feature parity before names.
6. Commit per milestone; do **not** push/force or open PRs without your say-so.

### Prerequisites & honest caveats
- **Building `Code.pul` needs CodeWarrior (`mwcceppc`)** — proprietary, you must supply/point `CC` to it. Agents can
  write/scaffold all code and wire Kamek, but a full compile + on-emulator test depends on that toolchain.
- Verifying the name actually changes needs **CodeWarrior + a clean MKW ISO (RMC?01) + Dolphin w/ Riivolution**.
- Exact vanilla character-name BMG message IDs and per-page set-sites will be **confirmed by stepping through Dolphin**;
  the approach and hook symbols are pinned, the literal IDs are the one unknown.

## Verification
- Repo 2: clean `BuildPulsar` produces a `build/Code.pul` identical-in-behavior to upstream (sanity that the toolchain works).
- Repo 1: build with the new `CharacterNames.cpp`, load in Dolphin + Riivolution over a clean disc, open Character
  Select, toggle Mario's alt-model dropdown, confirm the **name** updates in CSS → then nametag/results/award.
- Online consistency check: same-pack room (Pulsar already enforces this) shows the custom names to both players.

---

## Reference: architecture & findings (from research)

## Context

You want to understand how [Insane Kart Wii](https://github.com/insanekartwii/Insane-Kart-Wii) works and whether forking
[Pulsar](https://github.com/MelgMKW/Pulsar) is the right starting point for your own distribution ("Matthew Kart Wii").
I inspected both repos directly via the GitHub API. Key finding confirmed by the API:

> **Insane Kart Wii is a literal fork of `MelgMKW/Pulsar`** (`fork: true`, `parent: MelgMKW/Pulsar`, forked 2025-04-20).
> Its README is byte-for-byte Pulsar's. So yes — your instinct to fork Pulsar is exactly how IKW was made.

## How the system is layered

There are **three** distinct layers. Understanding which layer you touch is the whole decision.

### 1. The Pulsar engine (C++ / Kamek) — `Pulsar/PulsarEngine` + `Pulsar/GameSource`
- Pulsar is a **Kamek-based code engine**. Kamek (by Treeki) compiles C++ into a relocatable patch that loads
  over Mario Kart Wii's RAM at runtime — it does *not* edit the original DOL by hand.
- `PulsarEngine/` holds all the custom features as C++ modules: `Gamemodes/`, `Network/`, `Race/`, `UI/`,
  `Sound/`, `SlotExpansion/` (cup expansion), `Ghost/`, `Settings/`, `Config.cpp`, `PulsarSystem.cpp`.
- `GameSource/` is the decompiled/reverse-engineered MKW game structures the engine hooks into
  (`core/RK`, `core/egg`, `core/nw4r`, `core/rvl`, plus `symbols.txt` and `versions.txt` for the 4 regions).
- Pulsar slightly modified Kamek so it outputs **one combined binary** instead of four region binaries.

### 2. The build pipeline — produces `Code.pul`
- `BuildPulsar.bat` is the build script. It:
  1. Compiles every `.cpp` in `PulsarEngine/` with **CodeWarrior** (`CC` variable — you must supply the path;
     CodeWarrior `mwcceppc` is the proprietary GameCube/Wii compiler).
  2. Links the `.o` files with `KamekLinker/Kamek.exe`, resolving game symbols from
     `GameSource/symbols.txt` against `versions.txt`.
  3. Outputs `build/Code.pul` — the single engine binary the game loads.
- So the engine compiles to **one artifact: `Code.pul`**. That file + your track config is the distribution.

### 3. The Pulsar Pack Creator — `Pulsar/PulsarPackCreator` (C# WPF app)
- A Windows GUI (`Executable/Pulsar Pack Creator.exe`) that is how creators actually assemble a distribution
  **without writing any C++**.
- You feed it your tracks (cups, music/BRSTM, ghosts, character/vehicle slots) and it outputs:
  - the track files in the right slots, and
  - a **config file** that `Code.pul` reads at runtime to know about your cups, settings, modes, etc.
- The README states this explicitly: *"The software only outputs the tracks and a config file, but the code
  binaries can be modified to fit your needs."* That sentence is the fork-or-not decision in a nutshell.

### Final on-disk product
A Pulsar distribution ships as a **Riivolution-style folder** (an SD-card patch): `Code.pul`, the cup/track files,
config, BRSTMs, etc., loaded over a clean MKW disc via Riivolution (console) or Dolphin's Riivolution support.

## What IKW actually added on top of Pulsar

IKW restructured the repo into **two flavors** — `InsaneKartWii/` (full) and `InsaneKartWiiLite/` (lite) — each a
complete Pulsar tree. Beyond stock Pulsar they added a **multi-region build system** absent from upstream:
`Makefile`, `BuildPulsar_MultiRegion.bat`, `build_multi_region.sh`, `build_regions.py`, `merge_pul_regions.py`,
`adjust_map.py`, and a `.env`-driven config. They are at **v3.1.0** with heavy C++ engine changes (per changelog:
new items, 3D/object/RVL work, RKSYS changes). In short: IKW is a *deeply* engine-modified Pulsar, not just a track pack.

> Note: IKW directories contain `.env` files — I did not read them (per your global security rule), and you won't
> need them to understand the architecture.

---

## The two paths for "Matthew Kart Wii"

### Path A — Track pack only (no fork, no compiler)
**Use this if** you want custom cups/tracks/music/characters but are happy with Pulsar's stock gameplay, UI, and netcode.

- Tools needed: **Pulsar Pack Creator.exe** only (from `Pulsar/PulsarPackCreator/Executable`), plus a clean MKW ISO
  and a track collection (e.g. from the Custom Track wiki / archive).
- Workflow: open Pack Creator → define your cups and slots → point it at your track `.szs`, BRSTM, ghosts →
  it bundles the stock `Code.pul` + your config + tracks into a Riivolution folder → test in Dolphin.
- **No GitHub fork required.** You are a *content author*, not an engine dev. Fastest path to a playable
  "Matthew Kart Wii."

### Path B — Engine code changes (fork Pulsar, build `Code.pul` yourself)
**Use this if** you want to change gameplay/UI/network/modes — new items, custom physics, custom HUD, a bespoke mode, etc.
This is the path IKW took.

- Tools needed:
  - **Fork `MelgMKW/Pulsar`** (or, if you want IKW's multi-region tooling and lite/full split as a starting base,
    fork `insanekartwii/Insane-Kart-Wii` instead — but note its license `LICENSE.txt` and credit requirements).
  - **CodeWarrior for GameCube/Wii** (`mwcceppc.exe`) — the proprietary compiler `BuildPulsar.bat` expects via `CC`.
  - The bundled **KamekLinker** (`Kamek.exe`) and `KamekInclude/` — already in the repo.
  - Optional for debugging: MinGW `readelf`, a Dolphin map for symbol resolution.
- Workflow: set `CC` (and optionally `RIIVO` output) in `BuildPulsar.bat` → edit/add `.cpp` modules under
  `PulsarEngine/` → run the build → it emits `build/Code.pul` → drop that into a Pack-Creator-generated folder
  → test in Dolphin (Riivolution + a clean RMC[P/E/J/K]01 disc).
- You still use Pack Creator on top for the track/config side; Path B *augments* Path A, it doesn't replace it.

### Recommendation
Almost everyone should **start with Path A** to get "Matthew Kart Wii" booting with your own cups, then graduate to
Path B only when you hit a feature Pulsar's stock engine can't express. The two are composable — a Path A folder is
exactly what a Path B `Code.pul` slots into — so nothing is wasted by starting simple.

---

## Three-way comparison of Pulsar derivatives

| | Insane Kart Wii | MKMayhem | (upstream Pulsar) |
|---|---|---|---|
| Relationship | true GitHub **fork** of Pulsar | **source copy** (not a fork; `fork:false`, no parent) | base engine |
| Distinctive engine modules | `CharacterLayers.cpp`, `KMPInfo.cpp`, `Launcher.cpp`, `InputDisplay/`, multi-region build | `ItemModifier.cpp`, `ItemRain.cpp`, `CharRestrict.cpp`, `VehicleRestrict.cpp`, `DKW`, `VoteTimer`, `FrameLag`, `Discord` | core only |
| Flavors | full + `InsaneKartWiiLite` | single | single |
| License posture | own `LICENSE.txt` | MIT + some **AGPLv3** features + mkw-sp ports | MIT-ish |
| Notes | most mature (v3.1.0), heavy RVL/object work | README warns "modified parts may be AI-coded"; ports mkw-sp Input Viewer | — |

All three share the same `SlotExpansion/`, Pack Creator, and `Code.pul` build pipeline. **MKMayhem importing source instead
of forking matters for you:** if you base Matthew Kart Wii on MKMayhem you inherit its **AGPLv3** obligations on those
specific features (source disclosure, and "network use is distribution"). Forking Pulsar directly keeps you on the
permissive base.

## Why IKW's "additional characters" don't change the in-game name

This is **by design of the layering approach, not a bug you misconfigured.** In `InsaneKartWii/PulsarEngine/CharacterLayers.cpp`:

- IKW adds a dropdown setting per character (Characters settings pages 1–3). Selecting an "additional character" only
  overrides that slot's **model ID** (`U16_*_MODEL`, e.g. Mario `'mr'` → `'gn'`/`'sn'`) and **icon variant**
  (`U8_*_ICON`, the `'c'`/`'f'` prefix). Example: `if(...SETTINGS_MARIO) == 1) U16_MARIO_MODEL = 'gn';`
- The character's **name** is a BMG message resolved from the **base slot ID**, which never changes — you're still in
  the Mario slot, just loading a different model. So menus/nametags/results show "Mario".
- The `kmWrite` patches at the top ("NameTag Fix", "Team Preview Fix", "Results Fix", "Award Fix") only relocate where
  the **icon** is drawn — none touch the name text lookup.

**To make the name change** you'd hook the character-name BMG lookup and return a custom string keyed off the selected
setting/layer (the same `Settings::Mgr::Get().GetSettingValue(...)` value already read for the model). That is a Path B
(engine) change. This was almost certainly left out because each base slot has exactly one name string in vanilla BMG.

## Authoritative references
- Pulsar engine + Pack Creator: https://github.com/MelgMKW/Pulsar
- IKW (forked example to study): https://github.com/insanekartwii/Insane-Kart-Wii
- Kamek (the underlying patch engine): https://github.com/Treeki/Kamek
- Custom Track / MKW modding docs: https://wiki.tockdom.com  (direct fetch was 403 in my session; open in a browser —
  search "Pulsar", "Kamek", "Riivolution", "Custom Track" there for step-by-step guides)

## Suggested next steps (pick one and I'll help)
- **Path A kickoff:** I can walk you through Pack Creator setup, sourcing tracks, and a Dolphin/Riivolution test harness.
- **Path B kickoff:** I can fork Pulsar into a `MatthewKartWii` working copy, get the CodeWarrior + Kamek toolchain
  configured on your Windows machine, do a clean baseline `Code.pul` build, then scaffold your first custom C++ feature.
- **Deep-dive:** I can trace a specific subsystem (e.g. how `SlotExpansion` adds cups, or how `Network` enforces
  same-pack-only rooms) so you understand exactly where to hook a custom feature.
