<div align="center">

# bxnde-dmvcreator-props

**Prop list for the bxnde-dmvcreator editor: cones, barriers, road signs, lights and more.**

![version](https://img.shields.io/badge/version-0.1.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-HU%20%2F%20EN-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Prop list for the editor of bxnde-dmvcreator: 370 props in 11 groups. Optional: without it the editor offers a short list.

## Features

- Cones, barriers, road signs, lights, course parts, airfield, outdoor, office, workshop, containers, water
- Base game models only: nothing is streamed, players download nothing
- Add your own models in `server/custom.lua`

## Requirements

- bxnde-dmvcreator

## Installation

```cfg
ensure bxnde-bridge
ensure bxnde-dmvcreator-props
ensure bxnde-dmvcreator
```

## Server exports

```lua
-- { { group = 'cones', items = { { model = 'prop_roadcone02a', label = 'Traffic cone' }, ... } }, ... }
exports['bxnde-dmvcreator-props']:GetCatalog()
```

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
