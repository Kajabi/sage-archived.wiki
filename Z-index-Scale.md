Usage:
`sage-z-index(<key name>, <increment value>)`


Initial increment levels should be in units `100` (unless negative). For example, `sage-z-index('raised', 100)` will output `1100`.

If more granular adjustment is needed, the **smallest** increment should be a factor of `10` (`1110` and `1120`) **and not by `1`** (`1101` and `1102`).

Negative increment values need not follow this pattern, and can be decremented as necessary.

| key | value  | notes |
|--------|--------|--------|
|default| 0 | reset and parent for negative positioning |
|negative| -1 | |
|raised| 1000 | page widgets such as tooltips, dropdowns |
| alert | 2000 | raised priority on-page items: banners |
| underlay | 3000 | lower priority overlay, moved one level down from current position |
| nav | 4000 | uses underlay, not overlay |
| overlay | 5000 | |
| modal | 6000 | this is typically the highest level needed |
| -- | 7000 | reserved for future use |
| priority | 8000 | |
| nuclear | 9000 | use with extreme caution |
