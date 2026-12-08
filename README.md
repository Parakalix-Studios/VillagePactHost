# Village Pact Host for Bellwright

Village Pact lets each player run a village in the same Bellwright world. It adds village ownership and trust, separate squads and reservists, settlement and caravan tools, and farm permissions.

All Steam players use **Village Pact: Bellwright Co-op** from Steam Workshop. Only the machine hosting the world installs **Village Pact Host**. Windows dedicated servers also enable the same Workshop content in their server mod list.

## Choose your download

Use the [Village Pact release page](https://github.com/Parakalix-Studios/VillagePactHost/releases/latest) to match the host package to your Bellwright build.

| Hosting mode | Download |
| --- | --- |
| Start co-op from inside the Windows game | Windows co-op host ZIP |
| Run the Windows Dedicated Server app | Windows dedicated host ZIP |
| Join a world as a Steam guest | Workshop client |

## Install

1. Stop Bellwright. Save a copy of the world and back up any existing `dwmapi.dll`, UE4SS folder, and server configuration.
2. Extract the host ZIP separately. The README inside it lists the supported executable and its SHA-256.
3. Copy the contents of the ZIP's `files` directory into the matching installation's `Bellwright\Binaries\Win64` directory.
4. On a co-op host, enable Village Pact in the Mods menu. On a dedicated server, enable the same Village Pact client in the server mod list and select Steam platform mode.
5. Start with a new world or a copy of the intended world. Open Villages after joining and check that it shows the expected settlements and owners.

For a Windows dedicated administrator, set `VILLAGE_PACT_ADMIN_STEAM_ID` in the server process's launch environment and restart. Use the administrator's SteamID64. The server verifies the account before granting administrator access.

## Common questions

**Which client do my friends install?** All Steam players use the same Workshop item for either hosting mode. Keep the active mod list and versions matched with the host or server.

**Where are the host controls?** In a player-hosted world, enter `villagepact help` in the game console or use the Village Pact tab in the UE4SS window. See the [command guide](COMMANDS.md).

**Why is Keep Stocked waiting?** Check source stock, the required reserve, caravan availability, and access to the source village. If the dedicated server needs to create a route while empty, it waits for someone to join.

**Does it support console crossplay?** For this release, play on Steam with the Village Pact Workshop client.

**How do I roll back?** Stop Bellwright. Move the new loader and UE4SS directory into an archive, then restore your backup, including the matching save and mod settings.

Village Pact is a fan-made mod. See [LICENSE.txt](LICENSE.txt) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
