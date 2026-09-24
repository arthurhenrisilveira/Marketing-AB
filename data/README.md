# Dataset provenance

- **Dataset:** Marketing A/B Testing
- **Publisher:** Favio Vázquez
- **Canonical source:** https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing
- **License:** CC0 (as stated on the canonical Kaggle dataset page)
- **File:** `data/raw/marketing_AB.csv`
- **Rows:** 588,101
- **Raw SHA-256:** `BA82864B7D9979F4A6E9CC2BB8F8CBAD125323030D47DC10F1EBFD7DA3C04BCB`
- **Normalized SHA-256:** `DE6CE8DEF1A6559E9E5AB364FCE07CFE2E84F02DD407C3586EEA55743C7E17F2` (the LF-line-ending checksum of the earlier local copy)

## Schema

The source CSV has seven columns:

| Column | Meaning used in this case |
|---|---|
| `Unnamed: 0` | Source row index; dropped during preparation |
| `user id` | User identifier |
| `test group` | `ad` or `psa` |
| `converted` | Conversion outcome (`True`/`False`) |
| `total ads` | Number of ads observed |
| `most ads day` | Day with the highest ad exposure |
| `most ads hour` | Hour with the highest ad exposure |

## Row grain and context

Each row represents one user-level observation in the published marketing experiment. The publisher describes the dataset as a randomized ad-versus-PSA experiment. This repository accepts that description as dataset context; it does not independently verify assignment implementation, campaign dates, media platform, targeting rules, budget, or experiment operations.

## Known unknowns

The data does not contain campaign cost, revenue, margin, LTV, media-platform identifiers, targeting rules, campaign execution logs or a verified experiment-operations record. Consequently, the notebook reports conversion lift and estimated incremental conversions, while financial outputs remain hypothetical scenarios.
