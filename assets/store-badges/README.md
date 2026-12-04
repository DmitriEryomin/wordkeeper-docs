# Store badges

Official English badge artwork, kept locally so the homepage does not depend on third-party image requests:

- Apple: https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg
- Google Play: https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png

The homepage badges link to the app listings through the `href` attributes on each `.store-badge` anchor in `index.html`.

Preserve the artwork and its proportions. The Google Play PNG includes transparent clear space; the CSS accounts for it so both visible badges have the same height.
