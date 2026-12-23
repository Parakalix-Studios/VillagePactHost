# Village Pact Host for Bellwright

Village Pact lets each player run a village in the same Bellwright world. It adds village ownership and trust, separate squads and reservists, settlement and caravan tools, and farm permissions.

All Steam players use **Village Pact: Bellwright Co-op** from Steam Workshop. Only the machine hosting the world installs **Village Pact Host**. Windows dedicated servers also enable the same Workshop content in their server mod list.

## Choose your download

Use the [latest Village Pact Host release](https://github.com/Parakalix-Studios/VillagePactHost/releases/latest) to find the signed updater and match the host package to your Bellwright build.

| Hosting mode | What to use |
| --- | --- |
| Start co-op from inside the Windows game | Windows Host Updater and Village Pact on Steam Workshop |
| Run the Windows Dedicated Server app | Windows Host Updater to install both dedicated packages |
| Join a world as a Steam guest | [Village Pact on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3819265508) |

## Install

1. Stop Bellwright or the dedicated server. Back up the world and Village Pact settings.
2. Open the signed Windows Host Updater and choose the game or dedicated server installation. If you have updater 0.1.2, use **Check for updater updates** to get 0.1.3 and reopen it. With 0.1.0 or 0.1.1, download the signed updater from the latest release once and open it directly.
3. Choose **Check host files**, then **Install previewed update**. For dedicated servers, 0.1.3 verifies and installs both the Host files and server content. For co-op, enable Village Pact through Steam Workshop and Bellwright's Mods menu.
4. After verification, start the game or dedicated server. Run the dedicated server in Steam mode. Join and open Villages to confirm that it shows the expected settlements and owners.

For a manual install, follow the matching Host ZIP's README. On a dedicated server, also download the matching dedicated server content ZIP and merge its `Bellwright` folder into the installation root. The content belongs under `Bellwright/Content/Mods/VillagePactClient`.

For a Windows dedicated administrator, set `VILLAGE_PACT_ADMIN_STEAM_ID` in the server process's launch environment and restart. Use the administrator's SteamID64. The server verifies the account before granting administrator access.

## Common questions

**Which client do my friends install?** All Steam players use the same Workshop item for either hosting mode. Keep the active mod list and versions matched with the host or server.

**Where are the host controls?** In a player-hosted world, enter `villagepact help` in the game console or use the Village Pact tab in the UE4SS window. See the [command guide](COMMANDS.md).

**Why is Keep Stocked waiting?** Check source stock, the required reserve, caravan availability, and access to the source village. If the dedicated server needs to create a route while empty, it waits for someone to join.

**Does it support console crossplay?** For this release, play on Steam with the Village Pact Workshop client.

**How do I roll back?** Stop Bellwright, then choose **Restore last backup** in the updater. It restores both sets of dedicated files when the update installed both packages. If you installed the ZIPs manually, restore the Host files, the dedicated server content if applicable, and the matching save and mod settings from your backup.

Village Pact is a fan-made mod. See [LICENSE.txt](LICENSE.txt) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
