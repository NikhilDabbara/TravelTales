# TravelTales

TravelTales is a web-based travel planning app built with HTML, CSS, and vanilla JavaScript. It lets users browse destination highlights, search for places on an interactive map, and get an AI chatbot's help while planning a trip.

> Built in 2025 as a personal project to practice front-end web development and working with mapping/geolocation APIs.

## Features

- **Landing page with destination slideshow** — auto-rotating cards introducing destinations like India, France, Egypt, Japan, and Australia.
- **Login / Sign up pages** — basic authentication UI (`Login.html`, `Register.html`).
- **Age-based routing** — after searching, users are asked their age and routed to one of two tailored map experiences (`index_1.html` for 28+, `index_2.html` for under 28).
- **Interactive map search** — built with [Leaflet.js](https://leafletjs.com/) and OpenStreetMap tiles, geocoded via the Nominatim API.
- **Points of interest (POI) lookup** — fetches nearby hotels, hospitals, and lodges using the Overpass API, with toggleable map layers for each category.
- **Custom map markers** — for searched locations and POIs.
- **AI chatbot integration** — an embedded [Chatbase](https://www.chatbase.co/) widget to answer trip-planning questions.
- **Responsive navbar** — with a collapsible mobile menu.

## Tech Stack

- HTML5 / CSS3
- Vanilla JavaScript
- [Leaflet.js](https://leafletjs.com/) for map rendering
- [OpenStreetMap](https://www.openstreetmap.org/) tile layer
- [Nominatim API](https://nominatim.org/) for geocoding (place name → coordinates)
- [Overpass API](https://overpass-api.de/) for nearby points of interest
- [Chatbase](https://www.chatbase.co/) for the embedded AI chatbot widget

## Project Structure

```
TravelTales/
├── index.html          # Landing page with destination slideshow
├── index.js            # Slideshow + mobile menu logic
├── Login.html           # Login page
├── Register.html         # Sign up page
├── home.html            # Search/home page (age check, chatbot)
├── home.js              # Search handling + age-based redirect logic
├── home.css             # Home page styles
├── index_1.html         # Map search experience (28+)
├── index_2.html         # Map search experience (under 28)
├── script_1.js          # Map logic for index_1 (Leaflet, Nominatim, Overpass)
├── script_2.js          # Map logic for index_2 (Leaflet, Nominatim, Overpass)
├── style.css            # Landing page styles
├── styles_1.css         # Map page styles
├── styles_2.css         # Map page styles (variant)
├── image/               # Destination images and map marker icon
└── logos/               # Site logos
└── README.md            # A Readme file
```

## Getting Started 

This is a static front-end project with no build step or backend — it can be run directly in a browser.

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd TravelTales
   ```
2. Open `index.html` in a browser, or serve the folder locally for best results (recommended, since some browsers restrict `fetch` calls on `file://` URLs):
   ```bash
   npx serve .
   # or
   python3 -m http.server
   ```
3. Navigate from the landing page → Login → Home → search a destination to try the interactive map.

## Accessing the online web page
- To open TravelTales, go to ([TravelTales](https://nikhildabbara.github.io/TravelTales/))

## Notes

- The age-based routing and the two near-duplicate map pages (`index_1`/`index_2`, `script_1`/`script_2`) reflect an early experiment in tailoring the experience by user age; they share most of their logic.
- The chatbot is powered by a third-party Chatbase embed and requires no extra setup, but it depends on the original Chatbase bot ID configured in the script tag.
- There is no backend/database — login and registration forms are UI-only and don't persist user data.

## Status

This project was built as a learning exercise and is not actively maintained. Feel free to fork it and build on top of it.