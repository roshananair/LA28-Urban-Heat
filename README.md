# Urban Heat at the LA28 Olympic Venues

![LA28 Olympics & Paralympics](./images/2028_Summer_Olympics_Logo.svg)

**Author**: [Roshan Andres Nair](https://github.com/roshananair)

## About
This project maps Summer land surface temperatures around the land-based venues for the LA28 Summer Olympic Games. Using Landsat 8 Collection 2 Level-2 imagery from August of 2026, it compares surface temperatures within 500 metres of each venue with the mean urban surface temperature for the Los Angeles-Long Beach-Anaheim metropolitan area to identify which facilities are the most in need of heat mitigation planning.

## Repository Structure
 - LA28-Urban-Heat/
     - urban-heat.ipynb                 | Notebook for Analysis & Narrative
     - README.md                        | Project Overview
     - images/
        - 2028_Summer_Olympics_Logo.svg | LA28 Olympics & Paralympics Logo
     - data/
        - la28-facilities.csv           | LA28 Competition Facilities with Coordinates
        - tl_2026_us_uac20.shp          | U.S. Census Bureau 2026 TIGER/Line Urban Areas' Polygon Boundaries

## Data
### Datasets
1. **Landsat Collection 2 Level-2 Surface Temperature (`landsat-c2-l2`):** Thermal infrared surface temperature (`lwir11`) accessed via the Microsoft Planetary Computer STAC catalogue. 100 metre pixels are resampled to 30 metres and represent land surface temperature rather than shaded ambient air temperature.
2. **U.S. Census Bureau 2026 TIGER/Line Urban Areas (`tl_2026_us_uac20.shp`):** Polygon boundaries defining densely developed urban areas. Filtering to *Los Angeles–Long Beach–Anaheim, CA* establishes a regional urban baseline that excludes surrounding mountains, desert, and ocean.
3. **LA28 Competition Facilities (`la28-facilities.csv`):** Custom dataset of 19 LA28 Olympic venues in the Los Angeles metropolitan area with WGS 84 (`EPSG:4326`) coordinates, excluding temporary, water-based, and out-of-region sites.

### Data Access
1. **Thermal Imagery**: Landsat Collection 2 Level-2 Surface Temperature raster data can be accessed programmaticallly via the Microsoft Planetary Computer STAC API catalogue, `landsat-c2-l2` collection. 
2. **Urban Area Boundaries**: Polygon boundary shapefile can be accessed via the U.S. Census Bureau 2026 TIGER/Line Urban Areas portal. 
3. **LA28 Venue Locations**: Compiled into a .csv from the official venue list for LA28 Olympics and Paralympics, which was cross-referenced with Wikipedia venue location records.

## References
### Datasets
1. LA28. (2026). *LA28 Olympic and Paralympic venue list* [Data set]. https://la28.org/en/games-plan/venues.html
2. Microsoft Planetary Computer. (2026). *Landsat Collection 2 Level-2 (landsat-c2-l2)* [Data set]. U.S. Geological Survey. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2
3. U.S. Census Bureau. (2026). *TIGER/Line shapefiles: Urban areas* [Data set]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341

### Course
1. Galaz García, C. (2026). *EDS 220: Working with Environmental Datasets* [Course materials]. Master of Environmental Data Science (MEDS), Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/
