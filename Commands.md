| Command | Who can use it | What it does |
|---|---|---|
| `/ardanborn` | Everyone | Shows the plugin version |
| `/ardanborn give <players> <item> [amount]` | Ops (permission `ardanborn.give`) | Gives ArdanBorn items |

## `/ardanborn give`

ArdanBorn's items are vanilla items with extra data, so vanilla `/give` can't create them. Use this command instead. Tab completion lists every item.

| Item id | Item |
|---|---|
| `arkenstone`, `pearl_of_osse`, `feather_of_thorondor`, `honey_of_beorn` | A race template: the [Arkenstone](Arkenstone), the [Pearl of Ossë](Pearl-of-Osse), the [Feather of Thorondor](Feather-of-Thorondor) or the [Honey of Beorn](Honey-of-Beorn) |
| `<set>_<material>`, e.g. `arkenstone_diamond_boots`, `alqualonde_netherite_helmet`, `thorondor_diamond_helmet` | A finished armor piece. Sets: `arkenstone`, `alqualonde`, `thorondor` |
| `spear_of_the_havens` | A Spear of the Havens |
| `aeglos_diamond`, `aeglos_netherite` | Aeglos |
| `arkenstone_pickaxe_diamond`, `arkenstone_pickaxe_netherite` | An Arkenstone Pickaxe |
| `hunting_bow` | A Hunting Bow |

- `amount` is 1–64 and defaults to 1. Armor pieces don't stack, so you get that many separate pieces.
- Anything that doesn't fit in the player's inventory drops at their feet.

Example: `/ardanborn give @s arkenstone_netherite_boots`
