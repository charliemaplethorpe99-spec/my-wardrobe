# My Wardrobe

A mobile first wardrobe catalog and outfit planner. It uses plain HTML, CSS, and JavaScript with no package dependencies.

## Run it

Serve this folder from a local web server (PWA features require HTTPS or localhost). For example, with Python installed:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`. You can also deploy the contents of this folder to any static host that serves HTTPS. No build step or environment variables are required.

## Use

- Add pieces with an optional photo. Images are resized in the browser before being stored.
- Search, sort, and filter by category, season, occasion, and status. Use the piece menu to change availability, archive, restore, or delete.
- Get daily outfit combinations generated from available items only. Set an occasion, clothing feeling, and optional weather condition. Save, dismiss, or mark a saved look as worn.
- Build and save a custom outfit from available items.
- Set style and color preferences, export/import JSON backups, or delete your local data in Preferences & data.
- On supported browsers, use Install app or the browser's Add to Home Screen command.

## Storage and limits

Wardrobe data and photos are stored in this browser's local storage on this device. There is no account, server, cloud sync, analytics, weather service, or location access. Browser storage has finite capacity; photos are compressed, and the app gives a warning if storage fills. Export a backup periodically. Clearing this browser's site data may erase the wardrobe. Weather conditions are manual and optional. Automatic photo analysis is not available in this standalone build; photo fields are entered and reviewed manually. Outfit suggestions are simple local rules using category, color, season, occasion, warmth, and preference signals. They do not claim to know current weather or personal taste beyond settings and actions.

The service worker caches the app shell after its first network load for offline use. On first use, load the app while online. Browser support for installation and offline storage varies.
