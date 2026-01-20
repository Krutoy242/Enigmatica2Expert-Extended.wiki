# Recipe Design Guidelines

This document outlines the principles for creating and modifying recipes in Enigmatica 2 Expert Extended (E2EE).

## Core Concepts

### Terminology

- **Recipe**: Any method of obtaining resources in-game, including crafting, mining, smelting, researching, or dimension travel
- **Ingredient**: Any in-game resource such as items, blocks, experience points, Thaumcraft research, or environmental conditions
- **Complexity**: A measure similar to UU-value or EMC, representing the approximate time investment required to create an item for the first time

## Design Principles

The following guidelines are recommended practices rather than strict rules.

### ![](https://github.com/Krutoy242/mc-icons/raw/master/i/minecraft/crafting_table__0.png "Crafting Table") Crafting Recipes

These principles apply to all 3x3 crafting implementations, including:
- Standard Crafting Table
- ![](https://github.com/Krutoy242/mc-icons/raw/master/i/extendedcrafting/table_basic__0.png "Engineering Table") Engineering Table
- ![](https://github.com/Krutoy242/mc-icons/raw/master/i/forestry/carpenter__0.png "Carpenter") Carpenter

#### 1. Optimize Ingredient Variety

**Recommendation**: Limit unique ingredient types to approximately 3 per recipe.

![](https://i.imgur.com/a6QKMdR.png)

Rationale: Excessive ingredient variety increases crafting complexity and inventory management overhead. Consider creating intermediate components for more complex items.

#### 2. Avoid Mutable NBT Tags

**Recommendation**: Use items with static NBT data only.

![](https://i.imgur.com/XPq8E4a.png)

Rationale: Items with variable NBT tags (e.g., charge levels) can cause issues with AE2 pattern creation and automation.

#### 3. Balance Complexity Tiers

**Recommendation**: Use ingredients from similar progression stages.

![](https://i.imgur.com/Ej8czJx.png)

Rationale: Mixing items from vastly different progression stages can create progression inconsistencies and balance issues.

## Tooling

When adding recipes, use [Craft.zs](https://github.com/Krutoy242/Craft.zs) library, including modded crafting methods: 
- ![](https://is.gd/rwdlH4 "Arcane Workbench")![](https://is.gd/TQRbxa "Crucible")![](https://is.gd/e9guy0 "Runic Matrix")![](https://is.gd/bqGKt0 "Blood Altar")![](https://is.gd/GHcxlQ "Thermionic Fabricator")![](https://is.gd/6lQbg1 "Carpenter")

This will make recipe creating code clean and consistant.