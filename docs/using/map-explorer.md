# Map explorer

The Map explorer shows one indicator at a time across Ghana's **260 districts** or **16 regions**, the way statistical offices present their data: as a coloured map, a sortable table or a ranking.

[Open the Map explorer](https://www.ghanaopendata.com/explorer.html){ .md-button .md-button--primary }

## Choosing what to see

| Control | What it does |
|---|---|
| **Indicator** | What to map, grouped by theme: land and boundaries, elections, settlements, roads, places, land cover and carbon |
| **Measure** | A total, a density (per km² or, for carbon, per hectare) or, for land cover, the share of the district's area |
| **Level** | Districts or regions |
| **Area** | Zoom into one region and compare only its districts |
| **Release** | For indicators refreshed every month, the month to show |

Hover over a district to see its value; select it for its rank, a trend across releases, a link to its region profile and a button to open it in the GIS workspace.

## The indicators

| Theme | Indicators | Source |
|---|---|---|
| Land and boundaries | Area | OCHA Common Operational Dataset (2021) |
| Elections, 2024 | Constituencies, polling stations | Electoral Commission of Ghana |
| Settlements | Buildings | Overture Maps (OpenStreetMap, Google, Microsoft and others) |
| Roads | Road length, by class | Overture Maps (OpenStreetMap and others) |
| Places | Points of interest: health care, education, shopping, food, lodging and more | Overture Maps (Meta, Microsoft, Foursquare and others) |
| Land cover | Forest, cropland, grassland, built-up and more, as a share of area | Overture Maps, from ESA WorldCover satellite data |
| Carbon | Carbon stored in vegetation and soils, and its change: above-ground biomass carbon and soil organic carbon (tonnes, tonnes per hectare) | ESA CCI Biomass, NASA GEDI, SoilGrids (ISRIC); forest change from Hansen Global Forest Change and Global Forest Watch |

The Overture figures are refreshed every month and earlier months are kept, so you can follow change over time. Each building, road or place is counted in the district that holds the centre of its outline.

### Carbon and forest carbon

Carbon indicators show both the **stock** held in a district or region and its **change** over time:

- **Above-ground biomass carbon** estimates the carbon in trees and shrubs from ESA CCI Biomass and NASA GEDI, at 100 m and 1 km resolution. The explorer shows it in **tonnes per hectare** and as the district or region **total in tonnes**.
- **Soil organic carbon** is the stock in the top 30 cm of soil from SoilGrids (ISRIC), also in tonnes per hectare and tonnes.
- **Change** compares biomass between CCI years, and counts the carbon in areas of forest loss from Hansen Global Forest Change. Global Forest Watch's forest carbon fluxes show the emissions that follow.

Biomass is converted to carbon with a stated carbon fraction, and the soil depth and source year are shown with each figure. Satellites estimate biomass and soil models predict carbon, not measure every tree and soil sample, so treat the figures as estimates: compare districts with their uncertainty in mind, and keep the source and year with any number you publish.

The same values download with the district table and CSV, and open in the GIS workspace with every other indicator. For your own area, the [Earth Engine recipe](../gis/earth-engine.md#recipe-carbon-stock-and-change-for-a-custom-area) totals above-ground and soil carbon and estimates change.

## Points of interest on the map

Besides the coloured statistics, the map can show the places themselves: clinics, schools, cafés, shops, hotels, churches and mosques, bus stations and more, from Overture Maps.

- Open **Layers** on the map and tick **Places from Overture**, then choose the groups you want. Choosing a *Places* indicator turns its group on for you.
- Zoomed out, places are merged into rings. Each ring shows how many places it holds, and its colours show the mix of groups. Click a ring to zoom in.
- Once the view is about a degree across (roughly one district), each place appears as a coloured point. Hover over it, or tap it on a phone, for its name and type.
- The filter box under the groups finds places by name or type, for example *school*, *cafe*, *pharmacy* or *hotel*. It applies when you are zoomed in.

Only named places that Overture is reasonably confident about are drawn, so the map shows fewer places than the district counts, which include every open place.

## Buildings: four open sources side by side

The explorer compares four open sources of building footprints. They are kept apart, never merged, so you can see where they agree, where one is missing buildings, and what each knows about a building:

| Source | Who | What it adds |
|---|---|---|
| **OpenStreetMap** | Mapped by people | Type, levels, name, construction date, material and roof where someone recorded them |
| **Global Building Atlas** | Technical University of Munich | A height for every building, with its uncertainty, and where the footprint came from |
| **OpenBuildingMap** | GFZ Potsdam | Occupancy (residential, commercial, education...), storeys and floorspace |
| **GHS-OBAT** | Joint Research Centre | Construction period (before 1980 to 2010-2020), residential or not, height and compactness |

Choose an indicator from the *Buildings* groups: counts, footprint area, heights and storeys per district, **OpenStreetMap completeness** (OpenStreetMap buildings for every hundred in the Atlas), the share of buildings **built in each period**, the share that is **residential**, and the mix of **occupancy types**.

Zoom in to street level and the footprints themselves appear. In **Layers › Buildings** you can switch each source on or off and colour them by source, height, construction period, use or occupancy. Hover over a building, or tap it on a phone, for everything its source knows about it. Only the part of the map you are looking at is loaded, and only for the sources switched on, so it stays quick on a phone.

### 3D

Click **3D** in the map's tool column (under the Layers button) to see the buildings rise to their heights. Drag to move; right-drag, or use two fingers, to tilt and turn; click a building, a place or a district for its details. The tools, the **Layers** panel and the legend stay available in 3D: switch sources, colour modes, the indicator, boundaries, places or the background map and the 3D view follows. **Back to the 2D map**, or the 3D button again, returns to where you were.

The construction period is an estimate from satellite records of when each place was first built up; its accuracy is about 40 % for buildings before 1980 and over 65 % after. Most buildings in OpenBuildingMap have no known occupancy.

!!! note "Read with care"
    Open map data is uneven: some districts are mapped in more detail than others, and listings of places depend on what partners have collected. A high count can mean more activity, or simply better mapping. The figures are a starting point for analysis, not official statistics.

## Taking the data further

- **Download CSV** saves exactly what you see (needs a free account).
- **Copy link to this view** gives a link that opens the explorer with the same selection.
- **Open in GIS workspace** opens the same map in the workspace: the districts or regions coloured with the explorer's classes, with **every indicator as an attribute**, plus the places you have switched on as point layers. From there you can restyle, query, join, buffer, or count points in polygons, and export the result. The workspace layer holds the latest monthly release.
- The full table, every district and every month, is the dataset *Ghana district statistics from Overture Maps* in the data browser.
