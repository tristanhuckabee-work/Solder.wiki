## MVP
state: {
  - session: { user }
  - items: {
    - 0: { ... },
    - 1: { ... },
    - ...
    - items:   [ { }, { }, ... ],
    - sellers: [ { }, { }, ... ]
  - }
  - reviews: {
    - 0: { ... },
    - 1: { ... },
    - ...
    - reviews:   [ { }, { }, ... ],
  - }
  - cart: { items:   [ ... ] }
}