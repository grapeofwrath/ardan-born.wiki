*Three Rings for the Elven-kings under the sky, Seven for the Dwarf-lords in their halls of stone, Nine for Mortal Men doomed to die, One for the Dark Lord on his dark throne.*

The Rings of Power give great strength, and every one of them is **cursed**: while you wear one, the Shadow grows in you. Anyone can wear them.

## Finding a ring

Rings can't be crafted. They turn up in the chests of **ancient cities**, **strongholds** and **bastion remnants**.

| Ring | Chance per chest |
|---|---|
| Ring of the Seven | 3% |
| Ring of the Nine | 3% |
| Narya, Nenya, Vilya, the One Ring | 0.5% each, and only while that ring isn't already in the world |

The Three and the One are **unique**: only one of each exists at a time. See [Unique rings](#unique-rings).

## Wearing a ring

- Hold the ring in your **off-hand** and **right-click** to put it on. Right-click again to take it off.
- A ring only works while it's on and in your off-hand. Moving it out of your off-hand takes it off.
- Right-clicking with a ring in your main hand only reminds you to use the off-hand.
- Only the ring in your off-hand counts, so you can't wear two at once.

## The rings

| Ring | Power while worn | Shadow per second |
|---|---|---|
| **Ring of the Seven** (the Dwarves) | Ores drop more, as if your tool had about two more levels of Fortune, and sometimes 1–3 gold nuggets too. Each ore you mine adds **+1 Shadow** (greed); the Naugrim feel no greed. | 0.5 |
| **Ring of the Nine** (Men) | **Deathless:** a killing blow leaves you at 1 heart instead, for **+40 Shadow**. **Wraith-world:** monsters more than 8 blocks away don't notice you. | 1.5 |
| **Narya**, the Ring of Fire | Fire Resistance; your melee hits set foes alight; you and players within 8 blocks have Strength I. | 0.25 |
| **Nenya**, the Ring of Adamant | Water Breathing, Dolphin's Grace and Resistance I; your gear loses no durability. | 0.25 |
| **Vilya**, the Ring of Air | Speed I and Slow Falling; every 5 seconds you and players within 8 blocks heal 1 heart. | 0.25 |
| **The One Ring** | Strength II and Resistance I; monsters more than 6 blocks away don't notice you; and Deathless (+40 Shadow). | 2 |

- Ores for the Seven are coal, iron, copper, gold, redstone, lapis, diamond, emerald and nether quartz ore. Silk Touch drops aren't multiplied.
- Deathless doesn't save you from the void or `/kill`.
- The wraith-world stops monsters from noticing you; one that you attack can still fight back.

## Shadow

Shadow runs from 0 to 100 and is kept on your character, so it survives logging out. Your action bar shows it while a ring is on.

- **Rising:** while a ring is on, at that ring's rate. **Hobbits** gain Shadow at half the rate, greed included.
- **Falling:** while no ring is on, 1 every 10 seconds (about 17 minutes from 100 to 0).
- **[Miruvor](Evenstar)** lowers it by 15.

| Shadow | What happens |
|---|---|
| 25+ | Whispers in your ear |
| 50+ | Hunger, and now and then Darkness falls over you |
| 75+ | Wither I while the ring is on. When you take damage with the ring in your off-hand, there's a 20% chance it **puts itself on** |
| 100 | **The ring betrays you** (below) |

### Betrayal

At 100 Shadow the ring slips from your hand:

- It drops somewhere up to 16 blocks away.
- You get Wither II for 10 seconds, and your Shadow falls to 50.
- Two **Servants of the Enemy** (wither skeletons) come for you. If it was the One Ring, three **Ringwraiths** come instead: wither skeletons in black, riding skeleton horses.
- They hunt you for 2 minutes and then vanish. They drop nothing.

## Unique rings

Narya, Nenya, Vilya and the One Ring are unique.

- A dropped unique ring never despawns, and can't be burned, blown up or destroyed, with one exception: Mount Doom.
- If a unique ring is **lost**, it can be found again. Lost means:
  - its dropped item leaves the world without being picked up (it falls into the void, or is removed with `/kill`), or
  - no player has carried it in their inventory for **7 days**.
- Once a ring has been found again, any older copy still in the world **crumbles** the first time it's seen: when someone picks it up, opens the chest it's in, or logs in carrying it. *The ring slips away into shadow…*

### Mount Doom

Throw the **One Ring** into **lava or fire in the Nether** and it is unmade:

- Every online player's Shadow drops to 0.
- The whole server is told.
- Whoever threw it in gets 30 levels' worth of experience.

After that, the One Ring can be found again.

## For server owners

- Unique rings are tracked in `plugins/ArdanBorn/rings.yml`. Don't edit it while the server is running.
- Chests that have already been looted don't get new loot. To let rings keep turning up, turn on Paper's loot refills in `config/paper-world-defaults.yml` (no plugin needed):

  ```yaml
  lootables:
    auto-replenish: true
  ```

  Looted chests then refill between `refresh-min` and `refresh-max` after being looted (12 hours to 2 days by default), and `restrict-player-reloot` stops one player farming the same chest. Refilled chests can hold rings too, and unique rings still can't be duplicated.
- `/ardanborn give` can give any ring; see [Commands](Commands). Giving a unique ring makes that copy the current one.

A resource pack can give rings their own look via `custom_model_data` strings `ring_<ring>`, e.g. `ring_one`, `ring_narya`.
