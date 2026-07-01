# Publication Notes

## Dataset source and integrity

`data/global_superstore_orders.csv` is the `Orders` sheet from the original "Global Superstore" sample workbook - a well-known public BI teaching dataset (order-level transactions for a fictional global retailer, 2011-2014). It's widely used in Tableau/BI examples and tutorials; it is not real customer or business data.

**Important finding during cleanup:** a different export of this same dataset (`.csv`, tab-delimited, UTF-16 encoded) that was also present in the source material had a **corrupted `Discount` column - every single value was 0**. This was caught by an explicit range check (`df["Discount"].min()`/`.max()` both returning `0.0`), not by inspection. The published dataset here is pulled from the original workbook's `Orders` sheet directly, which has correct discount values ranging from 0 to 0.85. The notebook's Data quality check section keeps this validation step visible and calls out why it matters - it's a good example of why range-checking a field before trusting it matters, even for a field that looks fine on a quick `.head()`.

## What was excluded from the published dataset

- **`Customer Name`** - dropped from the published CSV as an extra precaution, even though the customer names in this specific public sample dataset are themselves fictional/synthetic (not real people). Not needed for any analysis in this project.
- **The `People` sheet** (regional manager names) and **`Returns` sheet** from the original workbook - not used in this analysis, so not published. The `People` sheet in particular lists named individuals (fictional, but named), which wasn't worth including for a dataset attribute that isn't part of this analysis.
- The original Tableau workbooks (`.twbx` files) built from this data in the source material were not copied into this repo - this project's published analysis is the Python notebook, not a BI-tool artifact.

## Cleanup performed

- Converted the source data from its original UTF-16, tab-delimited encoding to standard UTF-8 CSV (encoding only - no data values changed) to keep the published file a reasonable size (~12MB vs. ~35MB) and to avoid requiring readers to know about the encoding quirk just to open the file.
- Built a new, fully executed Python notebook (`global_superstore_analytics.ipynb`) from scratch - the earlier version of this project was a Tableau workbook; this notebook reproduces and verifies the same core findings (category/region performance, discount-profit relationship, top loss sub-category, monthly trend, shipping efficiency) independently in code.
- Verified the headline numbers from the original project's business analysis report against the code output before reusing them - e.g., "Tables sub-category loses $64,083" and "total sales ~$12.6M across 2011-2014" both matched exactly when recomputed from the raw data.
- Removed all institutional identifiers and prompt references from the write-up.
