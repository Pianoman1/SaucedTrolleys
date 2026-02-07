# SaucedTrolleys

A [SaucedCarts](https://github.com/your-repo/SaucedCarts) addon mod for Project Zomboid Build 42 that adds pushable trolley carts.

## Requirements

- Project Zomboid Build 42.13.1+
- [SaucedCarts](https://steamcommunity.com/sharedfiles/filedetails/?id=3651954650) (required dependency)

## Features

- **Trolley Cart** - A metal trolley cart for hauling goods
- **World Spawning** - Found in warehouses, storage units, tool stores, and retail locations
- **Craftable** - Assemble from scrap metal with MetalWelding 3
- **Visual Fill States** - Cart model changes based on how full it is (empty, partial, full)
- **Repairable** - Fix with scrap metal when worn down
- **Multiplayer Safe** - Fully synced, no duplication bugs

## Cart Stats

| Stat | Value |
|------|-------|
| Capacity | 50 |
| Weight Reduction | 90% |
| Movement Speed | 75% of normal |
| Base Weight | 5 kg |
| Condition | 100 |
| Repair Item | Scrap Metal |

## Crafting Recipe

**Assemble Trolley Cart** (MetalWelding 3)

| Material | Amount |
|----------|--------|
| Sheet Metal | 4 |
| Metal Pipe | 2 |
| Wire | 1 |
| Blow Torch | 3 (uses) |
| Welding Mask | 1 (kept) |

Awards 25 MetalWelding XP.

## File Structure

```
SaucedTrolleys/
├── common/
│   └── mod.info
└── 42/
    ├── poster.png
    └── media/
        ├── lua/shared/MyCartAddon/
        │   └── init.lua              # Cart registration
        ├── scripts/
        │   ├── items_saucedtrolley.txt    # Item definition
        │   ├── models_saucedtrolley.txt   # Model definitions (empty/partial/full)
        │   └── recipes_saucedtrolley.txt  # Crafting recipe
        ├── models_X/weapons/2handed/
        │   ├── TrolleyCart.fbx
        │   ├── TrolleyCartPartial.fbx
        │   └── TrolleyCartFull.fbx
        └── textures/
            ├── weapons/2handed/TrolleyCart_Atlas.png
            └── Item_TrolleyCart.png
```

## Spawn Locations

| Location | Chance |
|----------|--------|
| Warehouse | 50% |
| Storage Unit | 30% |
| Garden Store | 25% |
| Tool Store | 25% |
| Gigamart | 15% |
| Grocery Storage | 15% |
| Department Store | 15% |
| Electronics Store | 12% |
| Mall | 12% |
| Various Retail | 5-10% |
| Parking Lot | 6% |

## License

Open source. Contributions welcome.
