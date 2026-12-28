# NOTICE

poexd-data is an unofficial, fan-made project. It is not affiliated with, funded, or endorsed by
Grinding Gear Games or Tencent.

Path of Exile, Path of Exile 2, and all related names, game data, text, and images are trademarks
or copyrighted material of Grinding Gear Games. "流放之路" (the Chinese edition) is operated by Tencent.

## What the MIT License covers

The [MIT License](LICENSE) applies to this project's own work:

- the source code in this repository (the extraction, merging, and publishing pipeline), and
- the structure, selection, and arrangement of the published JSON files.

It does **not** apply to the game content inside those files. This project cannot grant rights
it does not hold.

## Data in the published files

The files published to `yehshune/poexd-data-dist` (GitHub Pages, jsDelivr) and to
`poexd-data.poexd.workers.dev` contain data from the sources below. If you reuse the data,
credit this project and the original source, and follow that source's terms.

### Path of Exile game files and official APIs

Mod tiers, stat translations, item names, atlas data, icons, and other game content are extracted
from the official Path of Exile client files and the official trade APIs (`/api/trade/data/*` and
`/api/trade2/data/*`, on pathofexile.com, pathofexile2.com, their regional sites, and Tencent's trade site). Simplified Chinese seeds in
`data/zh-cn/` come from the Tencent client.

All rights to this content remain with Grinding Gear Games (and Tencent for the Chinese edition).
This project does not license it to you. It is published for reference and for use by fan tools,
and your use of it is subject to Grinding Gear Games' own terms and policies.

### Exiled Exchange 2 / Awakened PoE Trade (MIT)

The matcher rules in `src/price-check/` are ported from the `dataParser` of Exiled Exchange 2, and
`data/price-check/poe2/` (stat grouping, comparison direction, icon URLs) was seeded from its
published data. `data/price-check/poe1/` was seeded the same way from the published data of Awakened
PoE Trade, as adapted by PoeXD. Exiled Exchange 2 is itself a fork of Awakened PoE Trade. Source repositories:

- https://github.com/Kvan7/Exiled-Exchange-2
- https://github.com/SnosMe/awakened-poe-trade

These parts are used under the MIT License, with the same terms as printed below:

```text
Copyright (c) 2020 Alexander Drozdov
```

### Path of Building Community (MIT)

`data/uniques/` and the published `poe1/uniques.json` and `poe2/uniques.json` are derived from
`src/Data/Uniques/*.lua` in Path of Building Community. `data/stat-aliases/` and the published
`*/stat-aliases.json` are partly derived from Path of Building's historical stat description files.
Source repositories:

- https://github.com/PathOfBuildingCommunity/PathOfBuilding
- https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2

These parts are used under the following license:

```text
Copyright (c) 2016 David Gowor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Game content inside these files (mod text, item names) still belongs to Grinding Gear Games, as above.

### Path of Exile Wiki

`data/synthesis-implicits/poe1.json` (which item slots each PoE 1 Synthesis implicit can appear on)
comes from the `synthesis_mods` Cargo table of the [Path of Exile Wiki](https://www.poewiki.net/),
and is merged into the published `poe1/mods-tiers.json`. Wiki content is provided under the wiki's
own license; see https://www.poewiki.net/wiki/Path_of_Exile_Wiki:Copyrights before reusing this
data on its own.

## No warranty

The data is provided "as is". It may be incomplete, out of date, or wrong after a game patch.
