
# Life System Added

- Players start with 3 lives.
- On death, lose 1 life.
- At 0 lives, automatically switched to Spectator on respawn/login.
- **Totem of Resurrection**: Item `dthardcoreplus:totem_of_resurrection`. Rename the item in an anvil to the target's exact username. Right-click to revive that **online** player to 1 life. Plays totem animation using this item's texture.
- **Totem of Exchange**: Item `dthardcoreplus:totem_of_exchange`. Rename to the target's username. Right-click to consume, giving the target +1 life and you -1 (can kill you). Plays totem animation using this item's texture.
- If target is offline, you'll receive a message and the item won't be used.

## Open in IntelliJ
This is a NeoForge Gradle project. Import with Gradle; run `gradlew genIntelliJRuns` if needed.
