# MinimapGatherTooltip

**Download:** [CurseForge](https://www.curseforge.com/wow/addons/minimapgathertooltip) · [Releases](https://github.com/asboind/MinimapGatherTooltip/releases)

A **WoW Forever** addon (Interface `16001`) that shows vendor sell price and Auctionator auction price when you hover gathering nodes on the minimap. This release is Forever only. A separate Retail package is planned later.

![Example: Kingsblood with vendor and auction prices](docs/screenshot.png)

## What you get in-game

- A compact panel beside the minimap (it does not replace the default game tooltip). The default spot is just left of the minimap.
- Item name, NPC vendor price, and Auctionator **Auction** line. The auction line is green when the auction price is higher than the vendor price, and gray when it is equal or lower.
- Works only while **Find Herbs** or **Find Minerals** tracking is active, and only for the matching node type.
- Position, anchor side, and scale are saved. Open them with `/mgt` or **Esc → Options → AddOns → MinimapGatherTooltip**.

## Requirements

| Dependency | Purpose |
|------------|---------|
| [Auctionator](https://www.curseforge.com/wow/addons/auctionator) | Auction prices; this addon does not ship Auctionator’s database |
| [GatherMate2](https://www.curseforge.com/wow/addons/gathermate2) and [GatherMate2_Data](https://www.curseforge.com/wow/addons/gathermate2_data) (recommended) | Live Forever herb and ore coordinates. Use **moonfann**’s GatherMate2_Data (**WoW Forever** file, red flower), plus GatherMate2 so the data addon can load. Marrtin’s classic data pack is not used. |
| Gathering tracking | **Find Herbs** or **Find Minerals** enabled on the minimap |

## Installation

1. Extract the zip into `World of Warcraft\_forever_\Interface\AddOns\`.
2. You should have a folder `MinimapGatherTooltip` containing:
   - `MinimapGatherTooltip.toc`
   - `Core.lua`
   - `Database.lua`
   - `Spawns.lua` (embedded fallback coordinates)
   - `NodeMap.lua`, `SpawnData.lua` (GatherMate integration)
3. `/reload` or relog.

## Limitations

- On Forever, the minimap node name is not readable from addon Lua (secret values). Herbs and ore are matched by **cursor position** against a spawn coordinate database.
- Dense zones can occasionally match a nearby node instead of the one under the cursor.
- A live node that is missing from the coordinate source will not show a panel until it is added to the data.

## How it works

1. Cursor over the minimap with a single-line node tooltip (multi-line quest pins are skipped).
2. Nearest gathering point on the current zone map. With **GatherMate2** and **GatherMate2_Data** enabled, coordinates are read from the Forever databases and cached in `MinimapGatherTooltipDB` until that data addon’s version changes. No `/gathermate` import is required. If either addon is missing, the embedded list in `Spawns.lua` is used.
3. Tracking gate: herbs only with Find Herbs, ore only with Find Minerals.
4. Prices from `C_Item` (vendor) and Auctionator’s API.

## Third-party data

- At runtime, coordinates prefer [GatherMate2_Data (Retail & Forever)](https://www.curseforge.com/wow/addons/gathermate2_data) by moonfann / Nevcairiel, **WoW Forever** file. Embedded `Spawns.lua` is the fallback. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Auctionator is a runtime dependency only; it is not bundled.

## License

Original addon code (Core, Database, TOC, and the Spawns build): **MIT** — [LICENSE](LICENSE).

The coordinate data in `Spawns.lua` is not original content; rights to the upstream database belong to the GatherMate2_Data project (CurseForge lists **All Rights Reserved**). Redistribution of derived coordinates should include attribution; see THIRD_PARTY_NOTICES.

## Version

See `MinimapGatherTooltip/MinimapGatherTooltip.toc` (currently **1.2.0**).