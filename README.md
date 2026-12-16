# wine-pogue downloads

Files that [wine-pogue](https://github.com/geoffwoollams/wine-pogue) and [Pogue](https://github.com/geoffwoollams/pogue) download on players' machines, kept apart from their own releases so that updating them never needs a new wine-pogue or Pogue release and never becomes wine-pogue's "latest" release.

- **DOSBox-X** (`dosbox-x-*` releases): wine-pogue's own build of [DOSBox-X](https://dosbox-x.com) for DOS games, made by wine-pogue's `scripts/build-dosbox-x.sh`, with [FluidSynth](https://www.fluidsynth.org) and the [GeneralUser GS](https://schristiancollins.com/generaluser.php) soundfont. Each archive has its licences in `dosbox-x/LICENSES`.
- **[`downloads.txt`](downloads.txt)**: which file wine-pogue downloads, its SHA-256 and the addresses to try. wine-pogue reads it from here (at most once a day); releases before pogue17 read the copy in [wine-pogue](https://github.com/geoffwoollams/wine-pogue/blob/main/downloads.txt), which is kept the same. Every download is checked against its SHA-256 before it is used.
- **[`knownapps.json`](knownapps.json)**: the games Pogue knows, by their program's SHA-256 or Store package name: their name, default options, notes and pictures (in [`art/`](art)). Pogue fetches it each time its library opens and matches every Windows, Windows 3.x and DOS game set up in it, and every Store app by its package name, so a DOS game's `GAUNTLET.EXE` shows as "Gauntlet II" with its icon. What a player changed themselves (a name, an option, an icon) is never replaced.

## knownapps.json

```json
{
  "format": 1,
  "apps": [
    {
      "id": "commander-keen-1",
      "title": "Commander Keen 1: Marooned on Mars",
      "exe": "KEEN1.EXE",
      "sha256": ["<the program's SHA-256>", "<another release's>"],
      "min_pogue": "0.7.0",
      "icon":  { "file": "art/commander-keen-1.png", "sha256": "<the PNG's SHA-256>", "background": "#a8a8a8", "align": "bottom" },
      "cover": { "file": "art/commander-keen-1-cover.png", "sha256": "..." },
      "wide":  { "file": "art/commander-keen-1-wide.png",  "sha256": "..." },
      "notes": [ "Press F1 in the game for its controls.",
                 { "text": "Needs its CD image for the music.", "level": "warning" } ],
      "options": {
        "dos": { "cycles": "auto 4000 limit 80000", "shader": "none" },
        "controls": { "a": "space" }
      }
    },
    {
      "id": "fruit-ninja",
      "package": ["HalfbrickStudiosPtyLtd.FruitNinja"],
      "options": { "windowed": true }
    }
  ]
}
```

- `id`: a short name for the entry, never changed once published (games remember which entry they took values from).
- `sha256`: a Windows, Windows 3.x or DOS game's program, one per release of it. `exe`, `kind` (`windows`, `win3x`, `dos`, `store`) and `releases` (a hash -> which release it is) are only notes for whoever keeps the list; Pogue ignores them.
- `package`: a Store (UWP) app's package name (`HalfbrickStudiosPtyLtd.FruitNinja`), or its family name (with the publisher's hash) to tell apart two publishers' packages of one name.
- `store_id` and `addons`, for a Store app: its Store ID (`9WZDNCRFHVNP`) and its free add-ons as the Microsoft Store's catalogue lists them (`store_id`, `token`, `kind`, `title`, `price`, `free`). Pogue turns them on when the Store can't list a game's add-ons (offline, a package it no longer knows, its servers gone). Only free ones: Wine can't check a purchase, so paid ones are never kept. The editor imports them from Pogue.
- `title`: the name shown in the library. A Windows game takes it when added (the Add dialog fills it in) and while it still has the name Pogue made up from its program; a Store app shows it instead of its package's own name. A name the player gave it always wins.
- `options`, for a Windows, Windows 3.x or DOS game: the same fields as its file in `~/.local/share/pogue/windows/<id>.json`: `args`, `env`, `runner`, `mangohud`, `gamemode`, `dxvk_hud`, `keep_size`, `zoom` and `windowed` (Windows 3.x: start in a window rather than full screen), `pointer` (Windows and Windows 3.x: `idle`, hidden until the mouse moves, the default; `shown`; `hidden`), `dos` (`cycles`, `shader`, `windowed`, `ipx`, `system_frame`, `no_vsync`) and `controls` (controller input -> action). For a Store app: `windowed`, `mangohud`, `gamemode`, `dxvk_hud`, `offline`, `block_net`, `block_ads`, `phone` (true, false, or null for wine-pogue's choice), `runner` (`normal`, `gecko`, `64only`), `exe` (a program inside the package, `Bin\\Game.exe`), `pointer` (as for Windows games) and `env`. Anything else is ignored.
- `env`: `NAME=value` lines. Variables that would make Linux or another program load code from somewhere are never taken from the list: `LD_*` (such as `LD_PRELOAD`), `PATH`, `HOME`, `XDG_*`, `PYTHON*`, `PERL5*`, `BASH_ENV`, the Vulkan layer and driver paths, Wine's own paths (`WINELOADER`, `WINEDLLPATH`, `WINEPREFIX` ...) and a few more (`UNSAFE_ENV` in Pogue's `src/knownapps_schema.rs`). Everything games use (`WINEDLLOVERRIDES`, `DXVK_*`, `VKD3D_*`, `MESA_*`, `__GL_*`, `SDL_*`, `PROTON_*` ...) is fine, and players can still set any variable themselves.
- `icon` (square: the library's cards), `cover` (2:3: Steam's library, for a game added to Steam) and `wide` (460:215, Steam's header shape: the top of the game's sidebar, also blurred behind the library and Steam's header): PNG or JPEG files in `art/` (JPEG keeps covers and banners small; Pogue 0.6.0 and older show only PNG ones), used only when they match their SHA-256. A picture that isn't that shape is placed on `background` (`#rrggbb`, or `#rrggbbaa`; transparent without one), in the middle unless `align` says `top`, `bottom`, `left`, `right` or two of them (`bottom left`).
- `notes`: shown in the game's sidebar, as boxes like its "Needs ... from a Windows PC" one: a string, or `{ "text": ..., "level": "warning" }` for a yellow one (`info`, blue, without a level).
- `min_pogue`: the first Pogue the entry is for (one that understands its options); older ones skip it.

Pogue's repository has an editor for this list, `tools/known-editor` (adds games from their programs, counts their SHA-256, finds names and pictures, sets every option, checks the list, tries it in Pogue and publishes it). Or: `pogue --known-entry <the game's program>` prints an entry for a game as it is set up on your PC, with its SHA-256, name and options: set a game up well, then paste its entry here. A changed entry reaches players the next time Pogue starts; values a player changed stay theirs, and values taken out of an entry go back to Pogue's defaults.
