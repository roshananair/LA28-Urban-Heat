# Urban Heat at the LA28 Olympic Venues

![LA28 Olympics & Paralympics](./images/2028_Summer_Olympics_Logo.svg)

## About

This notebook visualises Summer surface temperatures around the land-based venues for the LA28 Summer Olympic Games. Using Landsat 8 Collection 2 Level 2 imagery from August of 2026, the analysis compares surface temperatures within 500 metres of each facility with the mean urban surface temperature for the Los Angeles-Long Beach-Anaheim area to inform which facilites are the most in need of heat mitigation planning.

## Repository Structure
LA28-Urban-Heat/

├── urban-heat.ipynb (Notebook)
        
├── README.md
        
└── .gitignore (Contains Data Folder)

    └── data/

        ├── la28-facilities.csv (LA28 Competition Facilities with Coordinates)

        └── tl_2026_us_uac20.shp (U.S. Census Bureau 2026 TIGER/Line Urban Areas' Polygon Boundaries)

## Data

### Datasets
1. **Landsat Collection 2 Level-2 Surface Temperature (`landsat-c2-l2`):** Surface temperature (`lwir11`) accessed via the Microsoft Planetary Computer STAC catalogue. 100 metre pixels are resampled to 30 metres and represent land surface temperature rather than shaded air temperature.

2. **U.S. Census Bureau 2026 TIGER/Line Urban Areas:** Polygon boundaries defining densely developed urban territory. Filtering to *Los Angeles–Long Beach–Anaheim, CA* establishes an urban baseline that excludes surrounding mountains, desert, and ocean.

3. **LA28 Competition Facilities (`la28-facilities.csv`):** Dataset of 19 LA28 venues in the Los Angeles area with WGS 84 (`EPSG:4326`) coordinates (excluding temporary, water-based, and out-of-region sites).

### Data Access
Landsat Collection 2 Level-2 Surface Temperature raster data can be accessed via the Microsoft Planetary Computer STAC catalogue. Urban area polygon boundary shapefiles can be accessed via the U.S. Census Bureau 2026 TIGER/Line Urban Areas. The LA28 competition facilities list was compiled as a .csv from the official venue list for LA28 Olympics and Paralympics, which was cross-referenced with Wikipedia. Links to data sources can be found under _References_.

## References
1. LA28. (2026). *LA28 Olympic and Paralympic venue list* [Data set]. https://la28.org/en/games-plan/venues.html

2. Microsoft Planetary Computer. (2026). *Landsat Collection 2 Level-2 (landsat-c2-l2)* [Data set]. U.S. Geological Survey. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

3. U.S. Census Bureau. (2026). *TIGER/Line shapefiles: Urban areas* [Data set]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341