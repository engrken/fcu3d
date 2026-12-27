# FCU 3D — Development Notes

## West-side campus circulation and perimeter update — December 27, 2026

**Status:** Implemented and deployed to production on December 27, 2026. Production alias returned HTTP 200; deployed source commit: `161971ec17c7711141581ae7926ddf18c01f09a9` (deployment `dpl_AbMmQpR2BuLdeujhjw6NBAjdfv68`).

### Layout changes
- Replaced the straight covered-walk strip with a horizontal second-floor segment from Masa, a rounded transition, and a diagonal branch into the Suman–Petit hallway. The diagonal is narrowed to stay outside Petit's front footprint.
- Added the open hallway surface between the inner sides of Suman and Petit and connected the covered-walk end to that passage.
- Reworked the two directional slope surfaces: a straight descent toward the FCU Covered Gym between Petit and the Open Court, plus a lateral slope from the Petit frontage toward the Open Court.
- Raised the main road and the adjacent parking row to the covered-walk canopy datum (6.2 m surface elevation). Added two marked Parking Areas, a central Shed / Parking structure, and a curved car-exit turnout on the right.
- Removed the former tree row from the parking strip.
- Rebuilt the Goldenberg-side wall as a continuous, uniform-height boundary behind Goldenberg, along the outer side of Suman, and into the outside corner of the College Canteen. The run no longer crosses the Suman/Canteen frontage or the Emmanuel Gate.
- Added dedicated Campus Top-down and Campus Angled camera presets for review. Existing Suman camera presets remain.

### Verification notes
- The index module passed a JavaScript syntax parse after the geometry changes. The deployed canonical page was also checked for the new controls, diagonal path, parking zones, road elevation, and canteen-side wall endpoint.
- Exact dimensions/positions are coordinate-based approximations from the written layout brief. The referenced new top-down attachment was not available in the conversation file set during this revision; final alignment should be compared with that source diagram when accessible.
- No external map provider, database, or paid mapping service was added.
- Preserve the prior Suman frontage and Annex guardhouse/Annex building geometry.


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
