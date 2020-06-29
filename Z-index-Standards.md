

Initial increment levels should be by `100` unless negative. For example, `sage-z-index('raised', 100)` for `1100`. If more granular adjustment is needed, the lowest increment should be a factor of `10` (`1110` and `1120`) **and not by `1`** (`1101` and `1102`)

| key | value  | notes |
|--------|--------|--------|
|default| 0 | used for reset and negative positioning|
|negative| -1 | |
|raised| 1000 | page widgets, like tooltips, dropdowns |
| alert | 2000 | raised priority on-page items: banners |
| underlay | 3000 | lower priority overlay, moved one level down from current position |
| nav | 4000 | uses underlay, not overlay |
| overlay | 5000 | |
| modal | 6000 | |
| -- | | 7000 | reserved for future use |
| priority | 8000 | |
| nuclear | 9000 | |
