# FCU 3D — Development Notes

## Next development cycle: OpenStreetMap integration

**Status:** Planned — not yet implemented.

### Goal
Integrate OpenStreetMap (OSM) geographic data into FCU Explore 3D to improve the real-world positioning and layout of the Filamer Christian University campus, while retaining the existing custom Three.js campus scene and hand-built architectural models.

### Planned scope
1. Assess OSM coverage for the FCU Main and Annex campuses before implementation. Treat missing or incomplete OSM features as gaps to verify, not as proof that a feature does not exist.
2. Use OSM data for suitable geographic context, such as campus/building footprints, roads, access paths and surrounding features.
3. Convert geographic coordinates (WGS84 latitude/longitude) into the local Three.js coordinate system. Keep the transformation consistent across both campus areas.
4. Where useful, prepare and version extracted data as local GeoJSON/static assets in the repository. Prefer this over repeated client-side calls to public Overpass instances.
5. Overlay or reconcile OSM geometry with the existing custom Three.js models. Do not replace detailed hand-modelled buildings with generic extrusions without a specific reason.
6. Keep building names, departments, floor counts, entrances and descriptions grounded in verified campus references. Mark uncertain or estimated details clearly.
7. Add visible OpenStreetMap attribution in the experience and review applicable OSM/ODbL attribution, database and share-alike obligations before publishing any derived dataset.
8. Keep the implementation compatible with the existing static GitHub/Vercel deployment. Do not introduce a paid map provider, new database, Neon usage, or recurring infrastructure cost for this integration.

### Acceptance checks
- OSM-derived roads, paths and footprints align sensibly with the existing Main and Annex campus models.
- Coordinate conversion, scale, orientation and campus separation are consistent.
- Existing building selection, labels, jump-to-building controls, camera controls and responsive behavior continue to work.
- Missing, conflicting or inaccurate source features can be corrected without rebuilding the whole scene.
- OSM attribution is visible and relevant license obligations have been reviewed.
- No unnecessary runtime dependency on public Overpass services or paid mapping APIs is introduced.

### Implementation note
The current index.html already uses Three.js and JavaScript modules. This work is an incremental geographic-data integration; it is not a framework migration or a replacement of the current 3D modelling approach.
