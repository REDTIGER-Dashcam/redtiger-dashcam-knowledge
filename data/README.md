# Data dictionary

The CSV files use UTF-8, commas, and one header row. Filter by `model_id`, and keep the source and status fields when you reuse the data.

## Shared fields

| Field | Meaning |
|---|---|
| `model_id` | Folder name in `products/` |
| `source_id` | Record in the [source registry](../references/sources.md) |
| `status` | `confirmed`, `source_conflict`, or `to_be_verified` |
| `last_verified` | Date the source was checked, in `YYYY-MM-DD` format. Empty means it must be rechecked. |
| `notes` | Limits or context |

## Files

| File | One row means | Specific fields |
|---|---|---|
| [product-specifications.csv](product-specifications.csv) | One value from one source | `attribute`, `value`, `unit` |
| [sd-card-compatibility.csv](sd-card-compatibility.csv) | One storage range from one source | `storage_type`, `min_capacity_gb`, `max_capacity_gb` |
| [product-features.csv](product-features.csv) | One feature on one model | `feature`, `supported` (`yes`, `no`, or `unknown`), `details` |

## Read conflicts correctly

If the same model and attribute appear twice with `source_conflict`, the official sources disagree. Do not choose the higher value. Show both values, or use the value supported by every source.

An empty cell means the source did not give a value. It does not mean zero or no.
