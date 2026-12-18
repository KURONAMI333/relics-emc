# EMC for Relics

Adds authored ProjectE EMC values for Relics in Forge 1.20.1 and NeoForge 1.21.1. Trained relics have the same base EMC as fresh relics. ProjectE learns and reproduces the default fresh state; trained relic duplication is not intended.

## Targets

- **NeoForge 1.21.1**: Relics `0.12.14+` / ProjectE `PE1.1.0+` (21 relics, including Astral Satchel)
- **Forge 1.20.1**: Relics `0.8.0.13+` / ProjectE `PE1.0.1+` (28 relics)

## Design Notes

- Prices are author design choices anchored to ProjectE's 8,192-EMC diamond tier (`4,096` / `8,192` / `16,384` / `32,768`).
- Only `RelicItem` entries are assigned base EMC values. Non-relic helper or drop items (`relic_experience_bottle`, `golden_tooth`, `pet_bone`, `raw_meatball`, `cooked_meatball`, `solid_snowball`) are intentionally left unpriced.
- Under ProjectE's default configuration (empty component/NBT whitelist), ProjectE learns and reproduces the base item without Relics progression or Astral Satchel storage components, so transmutation and condensers output a fresh, empty default-state relic.
- **Note for Astral Satchel**: Empty your Astral Satchel before burning it in a Transmutation Table or Energy Condenser. Stored items are not reimbursed as EMC and will be lost.

## Building

Both ports are data-only `lowcodefml` JARs. Canonical source is under `ports/`.

Build both ports with Python 3.11+:

```bash
python3 build.py
```

Use `--cell forge1201` or `--cell neoforge1211` to build a single port. Outputs are deterministic data-only JARs under `build/`; no Gradle or host downloads are needed.
