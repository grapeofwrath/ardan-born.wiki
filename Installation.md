For server owners. ArdanBorn runs on **Paper 26.3**.

## Steps

1. Install [Origins-Reborn](https://modrinth.com/plugin/origins-reborn) 2.10.11 or newer. This is required.
2. Install the four optional addons below.
3. Put `ArdanBorn-*.jar` in `plugins/` and start the server.

## Optional addons

Some origins use powers from these Origins-Reborn addons. If an addon is missing, those origins still load and can be picked, but that addon's powers do nothing, and nothing is logged about it. Install all four for the full experience.

| Addon | Tested version | Used by |
|---|---|---|
| [Origins-Fantasy](https://modrinth.com/plugin/origins-fantasy) | 1.1.14 | Beorning, Defender, Naugrim, Noldor, Peredhil, Sindar, Small Size |
| [Origins-Magic](https://modrinth.com/plugin/origins-magic) | 1.0.18 | Beorning, Herbalist, Hobbit, Loremaster, Sindar |
| [Origins-Mobs](https://modrinth.com/plugin/origins-mobs) | 1.0.41 | Beastfriend, Beorning, Great Eagle, Healer, Herbalist |
| [Origins-Monsters](https://modrinth.com/plugin/origins-monsters) | 1.2.3 | Hobbit, Ranger |

## What happens on startup

- ArdanBorn copies its origins into `plugins/ArdanBorn/origins/`. Existing files are never overwritten, and deleted ones come back.
- It adds layer defaults to `plugins/Origins-Reborn/config.yml`, but only keys that aren't there yet:
  - layers are chosen in the order `origin` → `class` → `size`
  - `size` defaults to `size_normal`

## Hiding origins

- **Origins-Reborn's stock origins:** delete the ones you don't want from `plugins/Origins-Reborn/origins/`, or set `"unchoosable": "true"` in them.
- **ArdanBorn's origins:** set `"unchoosable": "true"` in the file. Don't delete the file, because it comes back on restart.

## Namespace

Everything uses the `ardanborn` namespace: power keys such as `ardanborn:delvers_instinct`, item data, and recipe keys.
