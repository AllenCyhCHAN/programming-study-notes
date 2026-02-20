# Other Notes (gotchas & cross-cutting)

## Date/Time format pitfalls

### yyyy vs YYYY (Java `SimpleDateFormat` and similar)

- **yyyy** = **calendar year** (what most people mean). Dec 30, 2024 → 2024.
- **YYYY** = **ISO week-year** (year of the week). Dec 30, 2024 can be week 1 of **2025** in ISO week date, so you get "2025" instead of "2024" near year boundaries.

Using `YYYY` by mistake around New Year can produce wrong years in logs or reports. Prefer **yyyy** unless you explicitly need week-year.

**Ref:** [Java’s SimpleDateFormat: yyyy vs YYYY — Dan Goldin (Medium)](https://medium.com/@dangoldin/javas-simpledateformat-yyyy-vs-yyyy-f3e785523589)

### Other date-format gotchas

- **MM** = month, **mm** = minutes (in many formatters). Mixing them swaps month and minute.
- **DD** = day of year in some APIs; **dd** = day of month. Same kind of bug if confused.
- **JavaScript `Date`**: months are 0-indexed (0 = January); days are 1-indexed.
- **ISO 8601**: use `yyyy-MM-dd` and 24h `HH:mm` to avoid locale/AM-PM issues.

## More subtle things worth knowing

- **Floating point:** `0.1 + 0.2 !== 0.3` in many languages — use decimal types or tolerance for money/equality.
- **Null vs empty:** `null`, `undefined`, `""`, `[]`, `{}` all differ; handle “missing” and “empty” explicitly.
- **String encoding:** default encoding can differ (e.g. UTF-8 vs platform default); set explicitly for I/O and APIs.
- **Off-by-one:** 0-based vs 1-based indexing, inclusive vs exclusive bounds (`start <= i < end` vs `start <= i <= end`).
- **Case and locale:** "STRING".toLowerCase() can vary by locale (e.g. Turkish "I"); use locale-specific methods when needed.
