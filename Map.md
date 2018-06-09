## Sending dragons
One can send a dragon to a location blocked by web client simply specifying the X and Y coordinates.

- First we end actions of a specified dragon by a `GET` request `/dragons/actionEnd/id.html` (where `id` is dragon's ID)
- Then a `POST` request to `/index.php?c=map&a=send`
  + Example data: `{ dragon: 1001, x: 19, y: 7 }`
- And finally following the redirect from previous step (usually to `/map/index.html`)


## Unlockable locations

| Location    | Type    | X  | Y  |
| :---------: |:-------:|:--:| :-:|
| The Cliffs  | Fight   | 8  | 2  |
| The Coast   | Fishing | 12 | 5  |
| The Lake    | Fishing | 22 | 2  |
| Nightleaf   | Item    | 18 | 8  |
| Dragon Cave | Misc    | 19 | 7  |

## Details

### Dragon Cave
- **Description:** Huge cave system once inhabited by adventurers and their dragons, but long abandoned and forgotten.
- **Details:** Can be used once to permanently increase by one the number of dragons a user can keep.

### Nightleaf
- **Description:** A strange plant with a very short lifespan
- **Details:** Can be visited once a day to collect 1x Nightleaf
- **Collecting:** Can be collected by a `GET` to `/map/grabItem/nightleaf.html`

### Fishing locations (The Coast, The Lake)
- **Description:** Catch some fish!
- **Details:** Refer to [Fishing](https://github.com/Sorebit/archdrgn/wiki/Fishing)

## Notes
- [Dragon Cave](https://github.com/Sorebit/archdrgn/wiki/Map#dragon-cave) and [Nightleaf](https://github.com/Sorebit/archdrgn/wiki/Map#nightleaf) tend to change places and disappear.