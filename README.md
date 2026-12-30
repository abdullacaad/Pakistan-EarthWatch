# Pakistan EarthWatch — Hydrology & Satellite Monitor
https://github.com/user-attachments/assets/781f163d-5d3d-4cf7-ab96-be36bd847f5d

**Pakistan EarthWatch** is a lightweight, client-side hydrological and satellite observation dashboard designed to monitor Pakistan’s major river basins, reservoirs, weather telemetry, and regional hazard alerts in real time.

Built with a minimal, high-contrast dark theme (`#000000` background with `#5A6268` and `#0600C2` accents), it combines open-source satellite imagery and meteorological APIs into a single interactive GIS command interface—requiring no backend server or API keys to run.

---

## Features

- **Interactive GIS Map (Leaflet):** Tracks major dams and barrages (Tarbela, Mangla, Chashma, Sukkur) and key cities across Pakistan with custom markers, tooltips, a toggleable **Map Legend**, and a **Reset PK View** button.
- **Flood & River Flow Heatflow Layer:** Visualizes basin-wide river discharge intensity across the Indus and Jhelum corridors using `leaflet.heat` powered by GloFAS data.
- **NASA GIBS Satellite Overlays:** Toggleable real-time satellite layers for:
  - Precipitation / Clouds (`IMERG_Precipitation_Rate`)
  - Land Surface Temperature (`MODIS_Terra_Land_Surface_Temp_Day`)
  - Aerosol / Smog Index (`OMPS_Aerosol_Index`)
- **Live Point Telemetry:** Click any dam, city, or arbitrary coordinate on the map to fetch 7-day temperature, rainfall, solar irradiance, and river discharge metrics.
- **Interactive Analytics (Chart.js):**
  - 7-day temperature and precipitation trend chart (NASA POWER)
  - Live temperature comparison across 8 major Pakistani cities
  - Reservoir river discharge bar chart (`m³/s`)
- **NASA EONET Hazard Feed:** Scans and maps active regional natural anomalies and hazard alerts in the Pakistan region.
- **Custom Location Bookmarks:** Pin and save custom map locations directly in the browser via `localStorage`.
- **Client-Side Data Export:** Download telemetry data for any selected station or point as **CSV** or **JSON**.

---

## Tech Stack & Data Sources

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (modular 3-file structure)
- **Mapping & Visualization:** [Leaflet.js](https://leafletjs.com/), [leaflet.heat](https://github.com/Leaflet/Leaflet.heat), [Chart.js](https://www.chartjs.org/)
- **APIs & Open Data:**
  - [NASA GIBS](https://earthdata.nasa.gov/eosdis/science-system-description/eosdis-components/gibs) — Satellite imagery tiles
  - [NASA POWER API](https://power.larc.nasa.gov/) — Daily temperature, precipitation, and solar irradiance
  - [Open-Meteo Weather API](https://open-meteo.com/) — Live city temperature comparisons
  - [Open-Meteo / GloFAS Flood API](https://open-meteo.com/en/docs/flood-api) — River discharge data
  - [NASA EONET](https://eonet.gsfc.nasa.gov/) — Regional hazard & event alerts

---

## Project Structure

```text
pakistan-earthwatch/
├── index.html   # Layout, map container, panels, and chart canvases
├── styles.css   # Custom dark theme (#000000, #5A6268, #0600C2) and responsive grid
└── app.js       # Map logic, NASA/Open-Meteo API calls, charts, bookmarks, and exports
