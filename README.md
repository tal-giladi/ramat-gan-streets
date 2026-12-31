# Ramat Gan streets

A small quiz for learning streets and house numbers in part of Ramat Gan.
Live: https://tal-giladi.github.io/ramat-gan-streets/

- `index.html` is the whole app. Progress and the starting point stay in the browser (localStorage).
- `streets.json` holds the addresses: `n` street name, `a` a list of `[number, lat, lon]`. A street with no known numbers has one point `p` instead.
- `walk.json` holds the walking network, used to work out walking times in the browser.

Run it locally with `py -m http.server 8080`.

Street, address and path data © OpenStreetMap contributors, under the ODbL. Some house numbers were read from Bing Maps.
