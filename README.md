# Pakistan-EarthWatch

Built Pakistan EarthWatch, a web-based hydrological and satellite observation dashboard focused on Pakistan's river basins, reservoirs, and weather telemetry.


https://github.com/user-attachments/assets/781f163d-5d3d-4cf7-ab96-be36bd847f5d



# Tech Stack & Data Sources

• Leaflet & leaflet.heat: Interactive mapping with dam and city markers, a toggleable map legend, and a river flow / flood heatflow layer.
• NASA GIBS: Satellite imagery overlays for precipitation/clouds, land surface temperature, and aerosol index.
• NASA POWER API: Multi-day temperature, precipitation, and solar irradiance trends.
• Open-Meteo & GloFAS Flood API: City temperatures and river discharge across major reservoirs and barrages, including Tarbela, Mangla, Chashma, and Sukkur.

# Project Files

• index.html — Dashboard layout and map containers
• styles.css — Styling and responsive interface rules
• app.js — Map layers, API requests, and telemetry logic
• Media/ — Project screenshot and media assets

# Running Locally

1. Clone the repository:bash
git clone https://github.com/rafay-os/Pakistan-EarthWatch.git
Use code with caution.
2. Open the project folder and launch index.html in your browser (or serve it with VS Code Live Server).
