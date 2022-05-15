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
  - cart: { items:   [ ... ] }
}
<!--- ## Stretch Goals
state: {
  - session: { user }
  - items: {
    - 0: { ... },
    - 1: { ... },
    - ...
    - items:   [ { }, { }, ... ],
    - sellers: [ { }, { }, ... ]
  - }
  - cart: { items:   [ ... ] }
  - favorites: {
    - items: [ ##, ##, ... ]
  - }
  - wishlist: {
    - items: [ ##, ##, ... ]
  - }
} --->