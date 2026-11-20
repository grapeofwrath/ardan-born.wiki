| Command | Who can use it | What it does |
|---|---|---|
| `/ardanborn` | Everyone | Shows the plugin version |
| `/ardanborn give <players> <item> [amount]` | Ops (permission `ardanborn.give`) | Gives ArdanBorn items |

## `/ardanborn give`

ArdanBorn's items are vanilla items with extra data, so vanilla `/give` can't create them. Use this command instead. Tab completion lists every item.

| Item id | Item |
|---|---|
| `arkenstone` | The Arkenstone, used to make the armor set |
| `arkenstone_<material>`, e.g. `arkenstone_diamond_boots`, `arkenstone_netherite_helmet` | A finished Arkenstone armor piece |
| `pearl_of_osse` | The Pearl of Ossë, used to make the Spear of the Havens |
| `spear_of_the_havens` | A finished Spear of the Havens |

- `amount` is 1–64 and defaults to 1. Armor pieces don't stack, so you get that many separate pieces.
- Anything that doesn't fit in the player's inventory drops at their feet.

Example: `/ardanborn give @s arkenstone_netherite_boots`
