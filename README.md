# minqlxtended-plugins

QLMatch tournament gameplay plugins (match state restore, tournament join
gate, referee chat-RCON, lobby redirect) formerly shipped inside qlsm's own
`ql-assets/data/minqlx-plugins/`. Moved out here so qlsm's own repo doesn't
carry match-specific gameplay content -- these are content for the `minqlx`
runtime pool (including qlsm's own `minqlxtended-patched` runtime, which
shares minqlx's plugin pool and shared dir by design -- see qlsm's
`ui/runtime.py`), not part of the platform itself.

## What's here

| File | Loadable on its own? |
|------|------|
| `tournament_access.py` | Yes |
| `chat_rcon.py` + `chat_rcon_acl.py` | Yes, both together (`chat_rcon` imports `chat_rcon_acl` as a plain module, not a minqlx plugin) |
| `lobby.py` | Yes |
| `match_restore_util.py` | No -- helper module `match_restore.py` imports |
| `match_restore_lab.py` | Optional add-on to `match_restore.py`; needs it loaded |
| `match_restore.py` | Yes, but needs `restore/` alongside it (see below) |
| `restore/` | Not a plugin -- the package `match_restore.py` imports (`codec.py`, `draft.py`, `items.py`, `qlmatch.py`) |

Each `.py` plugin ships its `.ql-plugin.json` sidecar next to it (cvars,
commands, label/description for qlsm's config editor and plugin-cvars UI).

## Adding this as a qlsm plugin repository

`qlsm-plugins.json` at this repo's root lists every plugin here **except**
`match_restore.py` -- qlsm Settings -> Plugin Repositories fetches a plugin
by a single bare filename over plain HTTP
(`<repo_url>/<filename>` + `<repo_url>/<filename[:-3]>.ql-plugin.json`), and
has no way to also pull in a directory of helper modules a plugin depends
on. `match_restore.py` needs `restore/` (four files) alongside it, so it
does not fit that one-file-per-download model and is deliberately left out
of the manifest.

To use the repository feature for everything else: push this repo somewhere
qlsm's host can reach over HTTP (a public GitHub repo works -- point at the
raw content root, e.g. `https://raw.githubusercontent.com/<you>/minqlxtended-plugins/main/`),
then add that URL in qlsm's Settings -> Plugin Repositories. Sync, then
download whichever of `tournament_access.py` / `chat_rcon.py` +
`chat_rcon_acl.py` / `lobby.py` / `match_restore_util.py` /
`match_restore_lab.py` you want -- they land in the operator tier of the
`minqlx` pool (`data/shared-plugins/minqlx/` on the qlsm host).

## match_restore.py: copy it by hand

`match_restore.py` and the whole `restore/` directory need to be copied
together into `ql-assets/data/minqlx-plugins/` on the qlsm host (or
committed there directly, the way it used to live inside qlsm's own repo) --
there's no repository-download path for it today. `match_restore.ql-plugin.json`
travels with it the same way the other sidecars do.

`match_restore_util.py` and `match_restore_lab.py` (both loadable via the
repository feature above) are optional companions `match_restore.py` itself
imports/complements -- copy them in too if you want the util helpers active or
the lab/debug command set.

## Requires qlsm's own minqlxtended fork

These plugins assume the native engine work shipped in
[alexeytihomirov/minqlxtended](https://github.com/alexeytihomirov/minqlxtended)
(qlsm's `minqlxtended-patched` runtime) -- e.g. `match_restore.py`'s native
`map_entities()` call, and the per-match demo capture cvars
(`sv_demoRecord`/`sv_demoCut`) documented in qlsm's own cvar catalog. They
were not verified against plain `minqlx` or vanilla `minqlxtended`.
