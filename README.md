# SF2E Shop Generator

Foundry VTT module for SF2E on Foundry V14 that creates a loot actor in merchant mode and fills it with randomly selected inventory from SF2E system compendia.

## Current behavior

- Creates a new SF2E `loot` actor in `Merchant` mode.
- Filters random inventory by item category, rarity, item level, traits/tags, and label text.
- Lets you choose the total number of generated items.
- Opens from the Actor Directory footer or from a Module Settings menu.
- Pulls items only from SF2E system compendia.

## Install

Install from Foundry's **Install Module** dialog with this manifest URL:

```text
https://github.com/almagest/sf2e-shop-generator/releases/latest/download/module.json
```

## Local Development

Copy the `sf2e-shop-generator` folder into your Foundry `Data/modules` directory, then enable the module in your world.

## Compatibility

- Foundry VTT `14.360`, maximum major version `14`.
- SF2E system `1.0.3`, maximum major version `1`.

## Notes

- Multiple selected tag filters are matched with `AND` semantics.
