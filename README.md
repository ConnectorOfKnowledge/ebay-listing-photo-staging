# eBay Listing Photo Staging

Temporary public host for photos being fed into eBay's Trading API
(`AddFixedPriceItem` / `ReviseFixedPriceItem`) at listing-creation time.
eBay downloads and re-hosts these on its own Picture Services (EPS) the
moment a listing is created — after that, the live listing no longer
depends on this repo. Folders get deleted once a listing is confirmed
live with `i.ebayimg.com` picture URLs.
