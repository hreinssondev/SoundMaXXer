# App Store assets

- `screenshot-1…5.jpg`: the 6.9" iPhone screenshots (1290×2796), in listing order.
  Taken on the iPhone with the debug launch flags (`-- -demoStatus` plus `-openLayerPicker`,
  `-showGraphic`, `-showAutoEq`, `-openGuardInfo`), then scaled up.
- `header-3840x1646` and `header-5244x2950` (`.png`, `.jpg`): the product page header, in both sizes App Store Connect lists. Made from `header.html` (`?w=…&h=…` sets the size):
  ```
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
    --force-device-scale-factor=1 --window-size=5244,2950 --screenshot=header.png "file://$PWD/header.html?w=5244&h=2950"
  ```
- `search-3840x1646` and `search-5244x2950`: the search-results asset, one large phone
  (`header.html?w=…&h=…&layout=search`).
