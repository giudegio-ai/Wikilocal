# Wikilocal

Enter an address and see the Wikipedia articles around it on a map, in the language you choose.

Single static page (`index.html`), no build step, no API keys.

## How it works

1. **Geocoding**: the address is turned into coordinates with [Nominatim](https://nominatim.org/) (OpenStreetMap). Alternatively, "Use my location" uses the browser Geolocation API.
2. **Nearby articles**: one call to the MediaWiki API using [`generator=geosearch`](https://www.mediawiki.org/wiki/API:Geosearch) on the selected Wikipedia edition (`en.wikipedia.org`, `it.wikipedia.org`, ...), combined with `coordinates`, `pageimages`, `extracts` and `info` to get title, distance, thumbnail, short intro and URL in a single request.
3. **Map**: [Leaflet](https://leafletjs.com/) 1.9.4 with OpenStreetMap tiles. Markers and the side list are linked: click either to open the article preview.

Language: English, Italiano, Deutsch, Français, Español, Português, Nederlands, Dansk, Svenska, Polski. The default is the viewer's browser language when it is in the list, otherwise English; a manual choice is remembered in the browser. Each edition is a separate encyclopedia, so local places often appear only in the local language.

Radius: 1, 5 or 10 km (10 km is the API maximum). Up to 50 articles per search.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

"Use my location" requires `https://` or `localhost`.

## Known limits

- **Nominatim usage policy**: max 1 request per second, no heavy use. Fine for a prototype; for production use a paid geocoder or self-host Nominatim/Photon.
- **Extracts**: the API returns intros for at most 20 pages per request. The others load when you click the article.
- **Tiles**: `tile.openstreetmap.org` is for light use only. Switch to a tile provider for production traffic.
