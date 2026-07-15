# Columbus PantryMap

An interactive map of ~90 mutual-aid food locations across Central Ohio — little free pantries, blessing boxes, and community fridges. Take what you need, leave what you can.

**Live map:** https://steveneedham.github.io/columbus-pantry-map/

Inspired by the University of Washington's [PantryMap pilot](https://www.washington.edu/news/2026/05/08/little-free-pantry-micropantry-community-fridge-pilot-app/) in Seattle.

## Features

- Category filters: little free pantries, blessing boxes, community fridges
- Search by name or neighborhood
- "Near me" geolocation
- Per-location popups with Google Maps directions and source links

## Data sources

- [Mini Pantry Movement map](https://mapping.littlefreepantry.org/)
- [Columbus Blessing Boxes Project](https://columbusblessingboxes.com/box-locations)
- [Bexley Freedge](https://bexley.org/freedge/)

Compiled July 2026. Stock varies and locations change — corrections welcome via issues/PRs.

## Tech

Single-file HTML app using [Leaflet](https://leafletjs.com/) and OpenStreetMap tiles. No build step, no backend.
