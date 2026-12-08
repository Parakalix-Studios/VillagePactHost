# Village Pact commands

Open the game console on the PC hosting a player-hosted world. Enter `villagepact help` for the full command list in that build.

| Task | Example |
| --- | --- |
| See ownership and connected players | `villagepact` |
| Assign Oakhold to Rowan | `villagepact assign Oakhold = Rowan` |
| Give Rowan access to Riverside | `villagepact trust Riverside = Rowan` |
| Revoke Rowan's access | `villagepact untrust Riverside = Rowan` |
| Inspect village stock and caravans | `villagepact stock Oakhold` and `villagepact caravans Riverside` |
| Keep 50 Flax in Oakhold and leave 10 at the source | `villagepact keep Oakhold Flax 50 from Riverside keeping 10` |
| Remove the Flax rule | `villagepact keep remove Oakhold Flax` |
| Enforce village permissions | `villagepact mode enforce` |

These examples use fictional village and character names. In a dedicated world, set up the server operator as described in the dedicated ZIP README. Village owner and trust permissions are separate from the dedicated administrator role.
