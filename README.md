# DragonQuestAddon — Minecraft Bedrock Add-On

DragonQuestAddon is a Minecraft Bedrock Edition add-on inspired by the classic Dragon Quest franchise. It adds three faithful custom mobs — the iconic blue Slime, the elusive Metal Slime and the little flying Dracky — as a behavior pack containing complete entity definitions, AI behaviors, combat stats and loot tables, plus a resource pack manifest ready to receive custom art. The mobs are spawnable, summonable and hostile toward players, with no experimental toggles required.

## Mobs

- **Slime (dq:slime)** — 14 HP, 3 attack damage. Panics when hurt but attacks players within 16 blocks. Can be leashed and tied to balloons. Drops 0–2 slime balls.
- **Metal Slime (dq:metal_slime)** — 6 HP, 2 attack damage. Completely immune to knockback, moves fast and panics when hit, spots players from up to 24 blocks. Drops 1 iron ingot or, rarely, 1 diamond.
- **Dracky (dq:dracky)** — 8 HP, 2 attack damage. Hovers and flies through the air, 1–3 blocks above the ground. Drops 0–1 feathers.

All three are nameable, affected by physics and can be summoned by command or spawn egg.

## Install

1. Obtain the `.mcaddon` file or the two pack folders (`DragonQuest_BP` and `DragonQuest_RP`).
2. Import:
   - Easiest: open the `.mcaddon` file on any device running Minecraft Bedrock Edition — Minecraft imports both packs automatically.
   - Manual: copy `DragonQuest_BP` into `com.mojang/behavior_packs` and `DragonQuest_RP` into `com.mojang/resource_packs`.
3. Create or edit a world and activate **Dragon Quest Add-On (Resources)** under Resource Packs and **Dragon Quest Add-On** under Behavior Packs.
4. No experimental gameplay toggles are needed.

## Use

1. Load the world with both packs active (enable cheats if you want to summon by command).
2. Summon a mob:
   - `/summon dq:slime`
   - `/summon dq:metal_slime`
   - `/summon dq:dracky`
3. Alternatively, use the spawn eggs available for all three mobs.
4. Fight them and collect the loot: slime balls from the Slime, iron ingots (or a rare diamond) from the Metal Slime, feathers from the Dracky.
5. Tip: the Metal Slime cannot be knocked back and panics when hurt — corner or trap it to land your hits. The Dracky hovers out of reach part of the time.

## Notes

- Textures, models, animations and sounds are not included. The mobs run on the default placeholder appearance; add client entity definitions, geometry and textures to the resource pack to give them their classic look.
- No natural spawn rules are included, so the mobs appear only via summon commands or spawn eggs.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/dc0dd1c8-23a5-43e0-8bbb-2b93548f5b9f?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=dc0dd1c8-23a5-43e0-8bbb-2b93548f5b9f
