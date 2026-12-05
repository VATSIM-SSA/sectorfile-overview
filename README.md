# VATSSA's Sector File Development Overview Repository

## How to Contribute

Branch Naming Conventions

- feature/
- bug/
- hotfix/
- docs/

## Commit Message Conventions

- <type>([optional scope]): <description> # subject
- type can be feat:, fix:, style:, doc:

## Current Global Plugins
### TopSky
- Stable: 2.5 (`Plugins/TopSky/TopSky.dll`)
- Beta: 2.6 beta 6 (`Plugins/TopSky/TopSky-beta.dll`)

### GroundRadar
- Stable: 1.6 (`Plugins/GroundRadar/GRplugin.dll`)
- No beta.

### Updating a plugin

1. Replace the DLL in `Plugins/<plugin>/`. Keep the file name exactly as it is.
   EuroScope profiles load the DLL by that name, and a renamed file is never
   removed from the sector repos (see below).
2. Put the release zip in `plugins-manage/<plugin>/` as the archive copy. That
   folder is not synced.
3. Update the versions above.
4. Open a PR to `main`. Merging it pushes the new DLL to every sector repo.

Only what sits in `Plugins/<plugin>/` is shipped. If a release also changes a
data file the plugin reads (for example `ICAO_Aircraft.json`), put that file in
the same folder.

## Deploying shared files to the sector-file repos

Files every sector-file repo should carry (plugin binaries, vATIS profile data,
GitHub issue templates) live **here** and are pushed out automatically on merge
to `main`.

Two files control it:

- [`.github/sync.yml`](.github/sync.yml) says **what** is synced.
- [`repository-management/sectors.yml`](repository-management/sectors.yml) says
  **where** it goes. The AIRAC workflows read the same list.

| I want to… | Do this |
|---|---|
| Sync a new file or folder | Add one `src`/`dest` entry under `sync:` in `sync.yml` |
| Onboard a new sector-file repo | Add it to `sectors.yml` |
| Stop syncing something | Delete its entry from `sync.yml` |
| Remove a file from every repo | Delete it in each sector repo by hand. The sync never deletes. |

Nothing else needs editing. The workflow
([`sync-to-sectorfiles.yml`](.github/workflows/sync-to-sectorfiles.yml)) reads
both files and does the rest.

### How it behaves

- **Add and overwrite only.** A file added or changed here is added or changed in
  every target repo. A file deleted here stays in every target repo. Files a
  sector keeps for itself (its own TopSky or GroundRadar settings, for example)
  are never touched. If a run ever stages a deletion, it stops without pushing.
- **`src` and `dest` may differ.** For example, `vatis/airports-json` lands at
  `Plugins/vATIS Profile/Airports`.
- **A missing `src` fails the run.** A sync that quietly does nothing is worse
  than one that visibly breaks.
- Repos sync **independently** (`fail-fast: false`). One broken repo never
  blocks the others. Each repo is serialised against itself, and a rejected push
  rebases and retries once.
- Only changed repos get a commit. The rest report "already up to date".
- Run it by hand from the **Actions** tab (`workflow_dispatch`):
  - `only`: sector codes to limit the run to, e.g. `FASA,FVHF`. Empty means all.
  - `dry_run`: shows what would change in each repo and pushes nothing.

## Current Sector File Repositories

> This list is documentation for humans. The list the automation actually uses is
> [`repository-management/sectors.yml`](repository-management/sectors.yml). Keep
> the two in step.

- [DGAC Accra](https://github.com/VATSIM-SSA/sectorfile-dgac)
- [DNKK Kano](https://github.com/VATSIM-SSA/sectorfile-dnkk)
- [FASA South Africa](https://github.com/VATSIM-SSA/sectorfile-fasa)
- [FBGR Gaborone](https://github.com/VATSIM-SSA/sectorfile-fbgr)
- [FCCC Brazzaville](https://github.com/VATSIM-SSA/sectorfile-fccc)
- [FIMM Mauritius](https://github.com/VATSIM-SSA/sectorfile-fimm)
- [FLFI Lusaka](https://github.com/VATSIM-SSA/sectorfile-flfi)
- [FMMM Antananarivo](https://github.com/VATSIM-SSA/sectorfile-fmmm)
- [FNAN Luanda](https://github.com/VATSIM-SSA/sectorfile-fnan)
- [FQBE Beira](https://github.com/VATSIM-SSA/sectorfile-fqbe)
- [FSSS Seychelles](https://github.com/VATSIM-SSA/sectorfile-fsss)
- [FVHF Harare](https://github.com/VATSIM-SSA/sectorfile-fvhf)
- [FWLL Lilongwe](https://github.com/VATSIM-SSA/sectorfile-fwll)
- [FYWF Windhoek](https://github.com/VATSIM-SSA/sectorfile-fywf)
- [FZZA Kinshasa](https://github.com/VATSIM-SSA/sectorfile-fzza)
- [GOOO Dakar](https://github.com/VATSIM-SSA/sectorfile-gooo)
- [GVSC Sal](https://github.com/VATSIM-SSA/sectorfile-gvsc)
- [HKNA Nairobi](https://github.com/VATSIM-SSA/sectorfile-hkna)
- [HTDC Dar es Salaam](https://github.com/VATSIM-SSA/sectorfile-htdc)
- [HUEC Entebbe](https://github.com/VATSIM-SSA/sectorfile-huec)

- [GOOOO Dakar Oceanic](https://github.com/VATSIM-SSA/sectorfile-goooo)
- [FAJO Johannesburg Oceanic](https://github.com/VATSIM-SSA/sectorfile-fajo)

- [AFRC Africa Central](https://github.com/VATSIM-SSA/sectorfile-afrc)
- [AFRS Africa South](https://github.com/VATSIM-SSA/sectorfile-afrs)
- [AFRW Africa West](https://github.com/VATSIM-SSA/sectorfile-afrw)
