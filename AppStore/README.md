# App Store assets

- `screenshot-1…5.jpg`: the 6.9" iPhone screenshots (1290×2796), in listing order.
  Taken on the iPhone with the debug launch flags (`-- -demoStatus` plus `-openLayerPicker`,
  `-showGraphic`, `-showAutoEq`, `-openGuardInfo`), then scaled up.
- `header-3840x1646.jpg`: the product page header. Made from `header.html`:
  ```
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
    --force-device-scale-factor=1 --window-size=3840,1646 --screenshot=header.png "file://$PWD/header.html"
  ```
