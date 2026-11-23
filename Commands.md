| Command | Who can use it | What it does |
|---|---|---|
| `/ardanborn` | Everyone | Shows the plugin version |
| `/ardanborn give <players> <item> [amount]` | Ops (permission `ardanborn.give`) | Gives ArdanBorn items |

## `/ardanborn give`

ArdanBorn's items are vanilla items with extra data, so vanilla `/give` can't create them. Use this command instead. Tab completion lists every item.

| Item id | Item |
|---|---|
| `arkenstone`, `pearl_of_osse`, `feather_of_thorondor`, `honey_of_beorn`, `light_of_the_trees`, `mallorn_leaf`, `star_of_elendil`, `evenstar`, `mathom`, `white_hand` | A race template: the [Arkenstone](Arkenstone), [Pearl of Ossë](Pearl-of-Osse), [Feather of Thorondor](Feather-of-Thorondor), [Honey of Beorn](Honey-of-Beorn), [Light of the Trees](Light-of-the-Trees), [Mallorn Leaf](Mallorn-Leaf), [Star of Elendil](Star-of-Elendil), [Evenstar](Evenstar), [Mathom](Mathom) or [White Hand](White-Hand) |
| `<set>_<material>`, e.g. `arkenstone_diamond_boots`, `alqualonde_netherite_helmet`, `thorondor_diamond_helmet` | A finished armor piece. Sets: `arkenstone`, `alqualonde`, `thorondor`, `lorien`, `mithril`. E.g. `lorien_diamond_chestplate` is a Cloak of Lórien |
| `spear_of_the_havens` | A Spear of the Havens |
| `aeglos_diamond`, `aeglos_netherite` | Aeglos |
| `arkenstone_pickaxe_diamond`, `arkenstone_pickaxe_netherite` | An Arkenstone Pickaxe |
| `hunting_bow` | A Hunting Bow |
| `phial_of_galadriel` | A Phial of Galadriel |
| `horn_of_gondor` | A Horn of Gondor |
| `miruvor` | A draught of Miruvor |
| `scimitar_of_isengard_diamond`, `scimitar_of_isengard_netherite` | A Scimitar of Isengard |
| `rune_stone_<rune>`, e.g. `rune_stone_westernesse` | A [rune-stone](Cirth-Runes). Runes: `westernesse`, `warning`, `frost`, `delving`, `harvest`, `vein` |
| `ring_<ring>`, e.g. `ring_one` | A [Ring of Power](Rings-of-Power). Rings: `seven`, `nine`, `narya`, `nenya`, `vilya`, `one`. Giving a unique ring (the Three or the One) makes that copy the current one, and any older copy crumbles |
| `athelas` | A sprig of [athelas](Morgul-Wound#athelas) |

- `amount` is 1–64 and defaults to 1. Armor pieces don't stack, so you get that many separate pieces.
- Anything that doesn't fit in the player's inventory drops at their feet.

Example: `/ardanborn give @s arkenstone_netherite_boots`
