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

### Backend
- `RouteService` has been refactored to load and save edge data directly from the database instead of file-based storage 
- `RouteService` and `main` now support slider value for route fetching
- Buffer-based tile selection has been added for routing via `get_tile_ids_by_buffer()` in `DatabaseClient`  
- Database-backed routing has been integrated with enriched edge data  
- `testarea` has been added to `AREA_SETTINGS` to enable faster local testing  
- Redis startup has been included in `invoke run-all` for smoother development setup  
- `OSMPreprocessor` has been split into two modules: `OSMDownloader` and `OSMPreprocessor` for better separation of concerns  
- `geocode_forward` in `main.py` has been modified to only give autofill suggestions based on the chosen `area_config`. Unit tests have also been added for `geocode_forward`.
- POI are shown with a small icon on the side. New functions in main.py to identify them: def _build_full_address and def _compose_photon_suggestions.

### Database and Cache

- The spatial data storage system has been overhauled  
- File-based grid and edge storage has been replaced with full database-backed persistence using PostGIS  
- `DatabaseClient` has been introduced to manage connections, table creation, and GeoDataFrame persistence  
- Dynamic ORM models have been implemented via `db_models` for area-specific edge and grid tables  
- PostGIS-based loading for edges and grid tiles has been integrated into both `OSMPreprocessor` and `Grid` modules  
- Saving to the database has been made available via the manual `invoke populate-database` task  



### Docker and OpenShift
