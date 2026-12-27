# Pakistan-EarthWatch
Built Pakistan EarthWatch, a web-based hydrological and satellite observation dashboard focused on Pakistan’s river basins, reservoirs, and weather telemetry.

https://github.com/user-attachments/assets/781f163d-5d3d-4cf7-ab96-be36bd847f5d
## Screenshot

![Pakistan EarthWatch Screenshot](Media/Screenshot.jpg)
# Key data sources & technologies integrated:
• Leaflet & leaflet.heat: Interactive mapping with dam and city markers, a toggleable map legend, and a river flow / flood heatflow layer.
• NASA GIBS: Satellite imagery overlays for precipitation/clouds, land surface temperature, and aerosol index.
• NASA POWER API: Multi-day temperature, precipitation, and solar irradiance trends.
• Open-Meteo & GloFAS Flood API: City temperatures and river discharge across major reservoirs and barrages, including Tarbela, Mangla, Chashma, and Sukkur.
# NASA EONET for regional natural hazard and event alerts
Chart.js for visualizing 7-day trends, city temperature comparisons, and reservoir discharge
localStorage & client-side file export for saving custom map pins/bookmarks and exporting station telemetry as CSV or JSON
