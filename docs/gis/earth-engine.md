# Earth Engine

The Earth Engine connector draws Google Earth Engine datasets over Ghana with **your own** Earth Engine account, and opens them in the GIS workspace under Ghana's boundaries.

## What you need

- A free Ghana Open Data account.
- A Google account registered for Earth Engine, and a Cloud project (for example `ee-yourname`). Registration is free for non-commercial and research use at [code.earthengine.google.com/register](https://code.earthengine.google.com/register).

## Step by step

1. Open **Tools › Earth Engine** (or **Earth Engine** in the workspace's Ghana Open Data group).
2. Type your Cloud project and press **Sign in with Google**. Approve read-only access to Earth Engine. A warning that Google hasn't verified the app may appear while the site is being verified: choose **Continue**.
3. Choose a dataset and press **Draw**. Dates and the clip to Ghana's border apply to all of them.
4. Look at the preview, then press **Open in GIS workspace**.

![Earth Engine land cover over Ghana](../assets/screenshots/earth-engine-land-cover.png){ .gh-shot }

![The same layer in the workspace](../assets/screenshots/workspace-land-cover.png){ .gh-shot }

## Datasets ready to draw

Cloud-free Sentinel-2, ESA WorldCover land cover, Dynamic World land use, Copernicus elevation, CHIRPS rainfall, Hansen forest loss, ESA CCI above-ground biomass, GEDI above-ground biomass, SoilGrids soil organic carbon, JRC surface water, WorldPop population, GHSL built-up surface, VIIRS night lights, MODIS burned area, Landsat surface temperature, HydroSHEDS river basins and urban boundaries. Any other Earth Engine asset can be drawn by its id.

## Pictures and values

The map layer is a picture, made for looking. To analyse the numbers behind it (elevation in metres, people per cell, rainfall in millimetres), use **Open values in GIS workspace** or **Download GeoTIFF** under the preview: they give the real values, clipped to Ghana, which the workspace's raster tools (zonal statistics, reclassify, raster calculator) work on, as do QGIS, R and Python. See [Analysis-ready data](analysis-ready.md).

## Recipe: carbon stock and change for a custom area

Use this recipe in the [Earth Engine Code Editor](https://code.earthengine.google.com) to total above-ground biomass carbon and soil organic carbon for any area you draw, and to see how the biomass carbon changed between two CCI years. It uses the same sources as the Map explorer's carbon indicators, so you can check a district or region or choose a different area.

```js
// Draw an area in the Code Editor and import it as a geometry called aoi.
var aoi = geometry;                       // e.g. a district polygon
var yearA = 2015;
var yearB = 2022;
var carbonFraction = 0.5;                 // IPCC default for biomass

// Above-ground biomass for a CCI year (Mg/ha, which is tonnes/ha).
var agb = function (year) {
  return ee.Image('ESA/CCI/Above_Ground_Biomass/V6_0/' + year).select('agb');
};
var carbonA = agb(yearA).multiply(carbonFraction);
var carbonB = agb(yearB).multiply(carbonFraction);
var change = carbonB.subtract(carbonA);   // tonnes/ha; negative means loss

// Soil organic carbon stock to 30 cm (tonnes/ha) from SoilGrids.
var soil = ee.Image('projects/soilgrids-isric/ocs_mean')
  .select('ocs_0-30cm_mean');

// Total tonnes in the area: tonnes/ha x m2 / 10,000 m2 per hectare.
var total = function (image) {
  return image.multiply(ee.Image.pixelArea()).divide(10000)
    .reduceRegion({ reducer: ee.Reducer.sum(), geometry: aoi, scale: 100,
                    maxPixels: 1e13, bestEffort: true });
};
print('Above-ground carbon, ' + yearA + ' (tonnes)', total(carbonA));
print('Above-ground carbon, ' + yearB + ' (tonnes)', total(carbonB));
print('Above-ground carbon change, ' + yearA + '-' + yearB + ' (tonnes)', total(change));
print('Soil organic carbon, 0-30 cm (tonnes)', total(soil));

// Carbon in forest lost between the two years (Hansen).
var lossyear = ee.Image('UMD/hansen/global_forest_change_2023_v1_11').select('lossyear');
var lost = lossyear.gte(yearA - 2000).and(lossyear.lte(yearB - 2000));
print('Above-ground carbon in forest lost, ' + yearA + '-' + yearB + ' (tonnes)',
      total(carbonA.updateMask(lost)));

Map.centerObject(aoi, 8);
Map.addLayer(carbonB, { min: 0, max: 150, palette: ['white', 'green'] },
             'Biomass carbon ' + yearB + ' (t/ha)');
Map.addLayer(change, { min: -50, max: 50, palette: ['red', 'white', 'green'] },
             'Biomass carbon change (t/ha)');
```

CCI Biomass has years 2007, 2010 and 2015 to 2022; use one of those. For GEDI's 1 km observations, use `ee.Image('LARSE/GEDI/GEDI04_B_002').select('MU')` as the biomass layer; its mean above-ground biomass density is also in Mg/ha. SoilGrids is a single prediction, so it gives the soil stock but not change over time. The forest-loss line is a first estimate: it applies the year-A biomass density to Hansen's loss mask. Global Forest Watch's forest carbon fluxes give emissions by driver and year, and the data catalogue gives each source's licence and citation.

!!! warning "Tiles expire"
    Earth Engine keeps a drawn layer's tiles for a limited time, usually some hours. Draw it again for a fresh layer, or download the values to keep them.
