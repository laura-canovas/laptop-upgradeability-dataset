# Laptop RAM & SSD Upgradeability Dataset

Open data from [WorksTogether](https://www.workstogether.online/) — a tech
compatibility checker built on verified manufacturer specifications.
Companion dataset to the study
**[State of Laptop Upgrades 2026](https://www.workstogether.online/research/state-of-laptop-upgrades-2026)**.

## Key finding

**66% of the laptop models with a known memory status in this dataset have
fully soldered RAM — 486 of 739 models** (extraction of 12 December 2026).
The remaining 253 models (34%) have replaceable memory slots. For 265 of
1,008 models (26%), the manufacturer documents consulted do not state
whether the memory is soldered, and 4 models vary by configuration.

For storage: 184 of the 541 models with a known SSD slot count (34%) have a
second SSD slot.

## Scope and limits — read before citing

- This dataset describes **the 1,008 laptop models in WorksTogether's
  verified database**, not the laptop market. The database skews heavily
  toward business laptops: 912 of 1,008 models are Lenovo (plus HP 46,
  ASUS 20, Acer 20, Dell 9, Apple 1).
- Of the 739 models with a known memory status, 734 are Lenovo and 5 are
  Dell. **Do not use this dataset to compare brands on soldered RAM** —
  coverage outside Lenovo is too thin.
- The dataset is a snapshot. It shows the current state of the database;
  it does **not** show a trend over time.
- Every specification was read from the manufacturer's own documents
  (spec sheets / PSREF-style references) and stored with its source.
  `manufacturer_source_url` gives the source document for the RAM/SSD
  facts of each row where one is recorded (844 of 1,008 rows).
- `ram_status` is derived, never guessed from a missing spec:
  - `fully_soldered` — verified soldered form factor and 0 memory slots
  - `partially_soldered` — ≥1 slot plus a verified soldered capacity
    (0 models in this extraction)
  - `replaceable_slots` — verified SO-DIMM/LPCAMM2 form factor and ≥1 slot
  - `varies_by_configuration` — status depends on the configuration
  - `unknown` — not stated in the manufacturer documents consulted
- Empty cells mean "not verified", never "absent" or "zero".
- Note on versions: the published study page reports the database frozen
  at 3 December 2026 (1,003 models; 485 of 738 fully soldered). This
  dataset is the 12 December 2026 extraction (1,008 models; 486 of 739).
  The headline share is 66% in both.

## Columns

| Column | Meaning |
|---|---|
| `brand`, `model` | Laptop brand and model name |
| `ram_status` | Derived memory status (see rules above) |
| `ram_slots` | Verified memory slot count |
| `ram_soldered_gb` | Verified soldered memory capacity (GB), if stated |
| `ram_max_gb` | Verified maximum memory capacity (GB) |
| `ram_type` | Verified memory type (e.g. DDR5, LPDDR5X) |
| `ram_form_factor` | Verified memory form factor (e.g. Soldered, SO-DIMM) |
| `ssd_slots` | Verified storage slot count |
| `ssd_interface` | Verified storage interface |
| `ssd_pcie_generation` | Verified PCIe generation of the SSD slot |
| `ssd_form_factors` | Verified SSD form factors (pipe-separated) |
| `manufacturer_source_url` | Manufacturer document the facts were read from |
| `manufacturer_source_title` | Title of that document |
| `source_verified_at` | Date the source was verified (YYYY-MM-DD) |

## Licence and citation

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
You may reuse these figures freely, including commercially, **with
attribution to WorksTogether and a link** to
https://www.workstogether.online/research/state-of-laptop-upgrades-2026

Suggested citation:

> WorksTogether (2026). *Laptop RAM & SSD Upgradeability Dataset*
> (extraction of 12 December 2026). https://www.workstogether.online/research/state-of-laptop-upgrades-2026

Check your exact model before buying parts:
[Laptop Upgrade Finder](https://www.workstogether.online/tools/laptop-upgrade-finder)
