## Sprint 3

### Frontend

- RouteForm has been refactored into SideBar
- Time estimate appears on the sidebar only when a route exists
- The location button has been moved from SideBar to MapComponent
    - Clicking the location button no longer inserts the user's coordinates into the From input box
- The From input box displays "Your location" as the first suggestion
    - Clicking "Your location" sets the From field to the user's coordinates
- MapComponent has been adjusted to remove vertical scrolling
- All frontend css files are now in frontend/src/styles/
- Some tests have been added for SideBar, LocationButton and MapComponent
- `fetchRoute` has been moved from `App.tsx` to `api/routeApi.ts` for better separation of concerns.
- Route drawing logic has been extracted from `MapComponent.tsx` into a new hook: `hooks/useDrawRoutes.ts`. It is still imported and used in `MapComponent`.
- The existing `types/` directory has been expanded with new type definitions:
  - `types/index.ts` now serves as a central export file and can be imported via `@type`.
  - New domain-specific type files have been added (e.g. `routes.ts`) to organize shared types more clearly.
- Improved test coverage and added JSDoc-style documentation.


### Backend

- ComputeModel has been renamed to EdgeEnricher that enriches ready prepared edges with AQI.
-The backend API (endpoint) has been refactored to accept coordinates in GeoJSON format and convert them into projected GeoDataFrames
- GeoTransformer utility has been introduced for seamless conversion between GeoJSON and GeoDataFrame formats
- RouteService has been updated to better handle input geometry and format route responses. 
    - Multimode-route computation has been introduced: fastest, best_aq, balanced.
    - Buffer zone logic has been added to extract unique tile_ids and filter enriched edges from relevant tiles
    - Route summary generation is introduced. 
- New util `route_summary.py` has been created. `time_estimate` logic has been moved from RouteService to utils/route_summary.py for clearer separation of concerns.
- RouteAlgorithm has been refactored to use shapely.STRtree for efficient spatial indexing and GeoPandas for edge data handling
- OSMPreprocessor has been improved to add tile_id metadata to every edge during preprocessing. Logic to split edges that span multiple tiles has been implemented, ensuring accurate tile-based indexing and enrichment

### Database and cache

### Docker and OpenShift

- Resource limits have been increased
- Timeout has been increased