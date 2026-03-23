# Foundry VTT Campaign Compendium

A custom Foundry VTT module containing a hand-built compendium for an original D&D 5e campaign world. Includes homebrew NPCs, monsters, items, quests, and scripted encounters — all structured as importable JSON and compatible with the dnd5e system.

## Contents

| Pack | Type | Description |
|------|------|-------------|
| `actors.db` | Actor | Custom NPCs and monsters with full stat blocks |
| `items.db` | Item | Homebrew weapons, armor, and consumables |
| `quests.db` | JournalEntry | Side quests and main story entries |

## Installation

### Method 1 — Install as a Module

1. Copy the `dang-campaign/` folder into your Foundry data directory:
   ```
   FoundryVTT/Data/modules/dang-campaign/
   ```
2. Restart Foundry VTT
3. Go to **Game Settings → Manage Modules** and enable `Dang Campaign Compendium`
4. The compendium packs will appear in your **Compendium Packs** sidebar

### Method 2 — Manual JSON Import

1. Open Foundry and navigate to the **Compendium Packs** tab
2. Right-click the target compendium → **Import Data**
3. Select the relevant `.json` file from the `packs/` folder

## File Structure

```
dang-campaign/
├── module.json          # Module manifest
├── packs/
│   ├── actors.db        # NPC and monster data (LevelDB)
│   ├── items.db         # Item data
│   └── quests.db        # Quest journal entries
└── README.md
```

## module.json

```json
{
  "id": "dang-campaign",
  "title": "Dang Campaign Compendium",
  "version": "1.0.0",
  "compatibility": {
    "minimum": "11",
    "verified": "12"
  },
  "packs": [
    {
      "name": "actors",
      "label": "Campaign Actors",
      "path": "packs/actors.db",
      "type": "Actor"
    },
    {
      "name": "items",
      "label": "Campaign Items",
      "path": "packs/items.db",
      "type": "Item"
    },
    {
      "name": "quests",
      "label": "Campaign Quests",
      "path": "packs/quests.db",
      "type": "JournalEntry"
    }
  ]
}
```

## Compatibility

- **Foundry VTT:** v11–v12
- **System:** dnd5e (D&D 5th Edition)

## Notes

All content is original homebrew — no copyrighted material from official sourcebooks is included.
