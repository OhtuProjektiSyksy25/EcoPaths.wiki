## Sprint 3

### Frontend

- `RouteForm.tsx` has been refactored into `SideBar.tsx`
- Time estimate appears on the sidebar only when a route exists
- The location button has been moved from `SideBar.tsx` to `MapComponent.tsx`
    - Clicking the location button no longer inserts the user's coordinates into the From input box
- The From input box displays "Use my current location" as the first suggestion
    - Clicking "Use my current location" sets the From field to the user's coordinates
- `MapComponent.tsx` has been adjusted to remove vertical scrolling
- All frontend css files are now in `frontend/src/styles/`
- Some tests have been added for `SideBar.tsx`, `LocationButton.tsx` and `MapComponent.tsx`
- `fetchRoute` has been moved from `App.tsx` to `api/routeApi.ts` for better separation of concerns.
- Route drawing logic has been extracted from `MapComponent.tsx` into a new hook: `hooks/useDrawRoutes.ts`. It is still imported and used in `MapComponent`.
- The existing `types/` directory has been expanded with new type definitions:
  - `types/index.ts` now serves as a central export file and can be imported via `@type`.
  - New domain-specific type files have been added (e.g. `routes.ts`) to organize shared types more clearly.
- Improved test coverage and added JSDoc-style documentation.
- `SideBar.tsx` now shows three different route options. A descriptive title, a time estimate, the total length in km and the average AQI are shown for each route option.


### Backend
- `ComputeModel` has been renamed to `EdgeEnricher` that enriches preprocessed edges with AQI.
- The backend API (endpoint) has been refactored to accept coordinates in GeoJSON format and convert them into projected `GeoDataFrame`s.
- `GeoTransformer` utility has been introduced for seamless conversion between GeoJSON and `GeoDataFrame` formats.
- `RouteService` has been updated to better handle input geometry and format route responses:
    - Multimode route computation introduced: `fastest`, `best_aq`, `balanced`
    - Buffer zone logic added to extract unique `tile_id`s and filter enriched edges
    - Route summary generation introduced
- New util `route_summary.py` has been created. `time_estimate` logic moved from `RouteService` to `utils/route_summary.py` for clearer separation of concerns.
- `RouteAlgorithm` has been refactored to use `shapely.STRtree` for spatial indexing and `GeoPandas` for edge handling.
- `OSMPreprocessor` improved to add `tile_id` metadata to every edge. Logic added to split edges that span multiple tiles for accurate tile-based indexing.
- Grid system implemented for 500m × 500m spatial tiles:
    - New `utils/grid.py` module created with `Grid` class
    - Grid creates regular tile grids over geographic areas using `GeoPandas`
    - Grid methods for querying tile IDs, centers, and spatial lookups
    - Tiles stored with metadata: `tile_id`, `row`, `col`, `center_lon`, `center_lat`
- Google Air Quality API integration:
    - New `services/google_api_service.py` module created with `GoogleAPIService` class
    - Fetches real-time air quality data (AQI) from Google Air Quality API
    - `get_current_conditions()` method retrieves AQI for specific coordinates
    - `get_aq_data_for_tiles()` fetches AQI for grid tiles

### Database and cache

### Docker and OpenShift

- Resource limits have been increased
- Timeout has been increased

## Sprint 4
 
### Frontend
- `RouteSlider` added.
- `DisplayContainer` renamed to `RouteInfoCard`.
- Small icons added in front of the Input container for POIs.
- Toggle button has been added to the sidebar to show/hide AQI colors on the map  
- AQI color display has been implemented on the map
- `useHightlightChosenArea.ts` highlights the chosen area by graying out the area outside the bbox.
- `AreaSelector` has been added, which lets the user choose an area. Map zooms and relocates to the chosen area, and the area highlight changes accordingly.
- The header has a button for changing the area.
- An error is given if the user tries to use the current location when outside the chosen area.

### Backend
- `RouteService` has been refactored to load and save edge data directly from the database instead of file-based storage 
- `RouteService` and `main` now support slider value for route fetching
- `RouteAlgorithm` has been refactored to use `igraph` for more efficient graph handling
- Buffer-based tile selection has been added for routing via `get_tile_ids_by_buffer()` in `DatabaseClient`  
- Database-backed routing has been integrated with enriched edge data  
- `testarea` has been added to `AREA_SETTINGS` to enable faster local testing  
- Redis startup has been included in `invoke run-all` for smoother development setup  
- `OSMPreprocessor` has been split into two modules: `OSMDownloader` and `OSMPreprocessor` for better separation of concerns  
- `geocode_forward` in `main.py` has been modified to only give autofill suggestions based on the chosen `area_config`. Unit tests have also been added for `geocode_forward`.
- POI are shown with a small icon on the side. New functions in main.py to identify them: def _build_full_address and def _compose_photon_suggestions.
- `EdgeEnricher` has been simplified and updated  
  - Edges have been joined with Google `raw_aqi` based on `tile_id`  
  - AQI has been calculated using `raw_aqi` and `env_influence`  
  - Creation of `EdgeEnricher` has been moved from `RedisService` to `RouteService`  
  - `GeoTransformer` has been moved to `utils`  
  - Tests for `RouteService` have been updated  
  - Columns `normalized_length` and `normalized_aqi` have been added  
- GoogleApiService has been refactored  
  - `get_aq_data_for_tiles` has been updated to fetch tile data in parallel  
  - `get_current_conditions` has been renamed to `_fetch_single_tile`  
  - Only `raw_aqi` has been populated; `pm2_5` and `no2` remain placeholders  
  - `GOOGLE_API_KEY` retrieval has been moved to `settings.py`  
. RedisUtils has been renamed to RedisService and moved to the appropriate folder
- Driving table has been extracted from OSM  
  - Traffic influence for walking edges has been calculated based on nearby driving roads  
  - Influence depends on distance, lane count, speed limit, and road type  
  - Results have been saved in the `traffic_influence` column  
  - `env_influence` column has been created to pass all influences at once to algorithm 
  - AQI values have been moderated using logarithm to avoid extreme values
  - Influence values can be modified from `config/influence_weights.py`
- Added `/api/areas` endpoint, which returns available areas and essential metadata.
- Added `/api/select-area/{area_id}` endpoint, which allows dynamic switching between areas.

### Database and Cache

- The spatial data storage system has been overhauled  
- File-based grid and edge storage has been replaced with full database-backed persistence using PostGIS  
- `DatabaseClient` has been introduced to manage connections, table creation, and GeoDataFrame persistence  
- Dynamic ORM models have been implemented via `db_models` for area-specific edge and grid tables  
- PostGIS-based loading for edges and grid tiles has been integrated into both `OSMPreprocessor` and `Grid` modules  
- Redis cache has been refactored and test coverage improved  
- Redis key has been changed to `area_tileid`   
- `setup.sh` has been added to root directory. This creates tables and populates database. 
- Invoke task `reset-and-populate-area` has been modified to take argument only about area.

### Docker and OpenShift

- The deployment database has been populated with Berlin and Test Area data.

## Sprint 5


### Frontend

- Route colours when showing AQ on map have been adjusted to match the US AQI index.
- RouteInfoCards can be clicked. When clicked:
  - The  chosen RouteInfoCard and it's route on the map are highlighted while the others are grayed out.
  - AQI comparisons are shown on the RouteInfoCard.
- App configured for mobile use with sidebar being collapsible in stages.

### Backend

- `save_gdf_by_tile` in `RedisService` has been adjusted so that the tile timeout is 3h instead of 1h.
- `GoogleAPIService` fetches the US AQI index instead of the Universal AQI index.
- `aqi_comparison_utils.py` has been added to calculate AQI differences between routes with Fastest Route as a baseline
- Add `logging` class / module. Check Logging documentation from wiki.

### Database and cache

### Docker and OpenShift

- Resource requests and limits have been adjusted in `deployment.yaml`.
- Deployment database has been updated with Helsinki and LA data.
- Deployment database has also been updated with London, Rome and Riyadh data.

## Sprint 6


### Frontend
- SideBar can now be adjusted freely on mobile, no more stages. 
- SideBar is now scrollable.
- User now gets errors as pop-ups.
- Input boxes are now easier to clear. On desktop, clicking an input box selects all text, while mobile users can use dedicated buttons.

### Backend

- Created a fallback for Photon using Geoapify.

### Database and cache

### Docker and OpenShift

- The app always updates to the newest version (no caching to the older versions of the app).
- Resource requests and limits have been adjusted in `deployment.yaml`.
- Inject MapBox token into the app container at runtime instead of baking it into the image.