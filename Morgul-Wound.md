*A cold blade's wound, that works its way toward the heart.* Strong undead can leave a **Morgul wound** that worsens in stages until it is treated. Left alone, it can kill.

## How you're wounded

Each **melee hit** from an eligible mob has a **10% chance** to wound you. You can only carry one wound at a time.

- **With [LevelledMobs](https://modrinth.com/plugin/levelledmobs) on the server:** undead of level **30** or higher can wound.
- **Without it:** wither skeletons can wound.
- Either way, the Servants of the Enemy and Ringwraiths sent by a betraying [Ring of Power](Rings-of-Power#betrayal) can always wound.

Undead are zombies and their kin, skeletons and their kin, the Wither, phantoms, zoglins, zombified piglins and undead horses. Server owners can change the chance and the level; see [below](#for-server-owners).

## The stages

The wound worsens every **3 minutes** you're online. Logging out pauses it.

| Stage | Effects |
|---|---|
| 1. A cold wound | Slowness I |
| 2. The chill spreads | Slowness I, Weakness I, Mining Fatigue I |
| 3. The shadow takes hold | As stage 2, plus Darkness and bouts of Wither I |
| 4. Fading | As stage 2, plus Darkness and Wither II until treated. **This can kill you.** |

Your action bar tells you when the wound worsens, and a faint grey smoke trails from you while you're wounded. Dying clears the wound.

## Treatment

| Treatment | Effect |
|---|---|
| A [Healer](Classes#healer)'s [Hands of the Healer](Powers#hands-of-the-healer) | Cures the wound completely |
| **[Athelas](#athelas)** | Cures the wound completely |
| **[Miruvor](Evenstar)** | Eases it by one stage and restarts the timer. A first-stage wound is cured |

## Athelas

*Kingsfoil. In the hands of the king it has a healing virtue.*

- **Finding it:** anyone breaking **ferns, large ferns or short grass** has a 1% chance to find a sprig. It doesn't drop in creative mode.
- **Using it on yourself:** right-click it to cure your wound.
- **Using it on someone else:** sneak and right-click a wounded player with it to cure theirs.
- Used on someone who isn't wounded, it gives Regeneration I for 5 seconds instead.
- Each use takes one sprig. It looks like a fern, but can't be planted or used in recipes.

## For server owners

Settings are in `plugins/ArdanBorn/config.yml`, created on first start. Restart the server after changing them.

```yaml
morgul-wound:
  enabled: true
  chance: 0.10        # per melee hit from an eligible mob
  min-level: 30       # LevelledMobs level needed to wound
  stage-minutes: 3    # online minutes before the wound worsens
```

- **LevelledMobs** is optional, and ArdanBorn has no code dependency on it: it reads the level LevelledMobs stores on each mob. Set `min-level` to suit your LevelledMobs rules. If its levels rarely reach 30 on your server (with weighted-random levels most mobs are low), lower it.
- Set `enabled: false` to turn wounds off entirely.

A resource pack can give athelas its own look via `custom_model_data` string `athelas`.
