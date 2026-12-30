## Driveway removal and refined Gym descent — December 27, 2026

**Status:** Implemented and deployed to production on December 27, 2026.

### Changes
- Removed the remaining elevated vehicular driveway deck, its connector apron and the painted lane markings.
- Removed the former flat curved vehicle-exit road surface. The former exit location now transitions into a continuous pedestrian slope toward the FCU Covered Gym.
- Replaced the short, straight Petit/Open-Court-to-Gym ramp with a longer curved ramp ribbon. Its height eases continuously from the upper landing level to the Gym level to avoid an abrupt straight drop.
- Removed the guardrails, mid-rails and railing posts from the former Petit-to-Gym descent. The transverse Petit-to-Open-Court slope remains open and without railings.
- Preserved the Gym, Open Court, Petit Building, campus perimeter streets, covered walk and unrelated stairs.

### Verification
- The inline Three.js module passed a JavaScript syntax parse after the geometry changes.
- Source assertions confirm that the vehicular driveway deck, connector apron, road markings and Petit-to-Gym railing assembly are gone, while the new slope and retained campus features remain.

## Roadside parking and Masa Building stair removal — December 27, 2026

**Status:** Implemented in the production-branch source.

### Changes
- Removed the two marked parking bays beside the elevated driveway, the central shed and its paved pad, and the short spur that connected the parking row to the driveway.
- Kept the elevated main driveway, its curved vehicle exit, road markings, covered walk and surrounding campus circulation unchanged.
- Removed Masa Building's exterior driveway stair flight, tread/stringer geometry and stair handrails.
- Restored the Masa ground-level support columns at the former stair opening. Retained the open ground floor, two upper floors, façade, second-floor hall entrance/landing and connection to the College of Nursing corridor.
- Left all other campus stairways and the Annex campus geometry unchanged.

### Verification
- The embedded Three.js module passed a JavaScript syntax parse after the edit; the existing browser CDN imports were preserved.
- Source checks confirmed the roadside parking and shed labels/geometry and the Masa exterior stair block are absent, while the raised driveway and covered-walk geometry remain.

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


## 2026-12-28
- Added the sloped stair from the driveway to the terrace, walks to the Mini Hospital and Guest House, and a sidewalk behind Centennial to Robbins.
- Carried the covered walk down to the Welcome gate with the boundary wall beside it; the wall no longer crosses the existing walk.
- Added the President's Flat north-side entrance stair and door, and the FCU seal on the Elementary Building.
- OSM: not applied. The build environment could not retrieve OSM data; a `.osm` export of both campuses is needed to assess coverage.

## 2026-12-28 (site photos)
- Replaces the earlier level second-floor deck: the Masa covered walk is now at courtyard level (Y=1.55) under a vaulted green roof, with a WALK RIGHT arch and a tall sloping truss canopy to the Petit/Suman passage.
- Added the driveway behind Masa, the three-table waiting shed behind block-letter FCU, Petit signs and ramp railing, the historical landmark and the blue College Canteen.
- The curved descent now starts south of the covered walk.

## 2026-12-28 (Masa, Petit and gym photos)
- The covered walk again reaches Masa's second floor (Y=3.6), ramping up from the WALK RIGHT arch; added the MIS Office, VP Admin Office, the driveway stair and the second-floor walkway to Brodbeck and Roblee.
- Added Petit's open-court side (University Enterprise Office, P.E. Room, University Chapel) and the gym's arched sides, painted court, stage, seal and hoops.

## 2026-12-28 (structure photos)
- Gym: gable metal roof (yellow gable ends) replaces the hip roof; court seal, sideline lettering, hanging lamps.
- Open court: grey/ochre volleyball court with blue posts, referee chair and floodlights; parked cars removed.
- Masa/Brodbeck court faces: raised planter with college banners, zigzag stair, building names.

## 2026-12-28 (stairs, driveway, fixes)
- Brodbeck: single switchback stair (ground to third floor) replaces the overlapping flights.
- Petit railing stops at the end of the building.
- Suman frontage: removed the old booth and canopy blocking the historical landmark.
- Perimeter wall runs straight into the College Canteen corner.
- Driveway climbs from the Welcome, round behind Masa; stair goes down from it to the covered walk. Centennial's own base is unchanged.

## 2026-12-28 (Centennial on the hill)
- Centennial, Robbins Hall and everything uphill behind them are raised 5 units, level with the top of the driveway.
- Front stairway from the Welcome road up to Centennial's entrance. Keep these levels together (HILL constant).

## 2026-12-28 (driveway photo)
- Driveway climbs from the Welcome, then runs level with Centennial's ground floor.
- Covered walk on its left (facing AVCC): raised to driveway level, blue railing, banner wall, blue-edged roof.
- Palms and planters along Centennial's side.
- Open: President's Flat, Guidance Office side and AVCC still sit at the old ground level.

## 2026-12-28 (corrections batch)
- One smooth covered walk from the Welcome; no steps on it. Centennial's added front stair replaced by a paved incline.
- Centennial: side hallway (ground to 3rd floor) on the driveway face; roof slab trimmed to the face.
- President's Flat moved to the walk, 2nd floor level with it, stair at the back; CHTM extended; two flights down (Guidance Office, then the opening to the gym).
- Flat ground beside the guest house stair; longer road slope behind Masa.
- Longer Emmanuel gate and canteen, hallway/stairs toward Goldenberg, waiting shed, car exit gate.
- One wall style around the campus; CR moved; walled Prayer Garden with gate; Robbins stair moved.

## 2026-12-28 (Centennial entrance photo)
- Level forecourt with a yellow crossing, then a smooth incline to the Welcome gate.
- Raised entrance platform, blue ramp on the right, hallway beside the doors, open side window.

## 2026-12-28 (open court, gym photos)
- FCU letters moved to the planter in front of Masa; solid switchback stair between Masa and Brodbeck.
- Roblee: two-floor hallway facing the gym, laboratory signs, link stair from the Brodbeck walkway; arches at the Roblee end of the gym.
- Open: Brodbeck walkway (3.6) and Roblee second floor (0) are at different heights in the model.

## 2026-12-29: waiting shed seen from Brodbeck
- Rebuilt the shed, baluster rail, rock retaining wall, red planter, utility block, steps and west-end palms from site photos.
- Removed the FCU letters, volleyball net, net posts, referee stand and floodlights. Court lines stay.
- Added the Shed View button.

## 2026-12-29: walls and Emmanuel gate shed
- Removed all campus perimeter walls (user request).
- Centennial's walls now close both ends of the side hallway.
- Turned the Emmanuel gate shed lengthwise, east-west, with the car exit gate beside it.

## 2026-12-29: stairways and slopes from annotated screenshots
- Goldenberg's south wing is now an open two-level stairway (left and right flights to a landing, then up to the 2nd floor).
- President's Flat: entrance door in the covered walk wall, landing, stair down the east face. Removed the back stair.
- Raised the Welcome frontage to ground level and lengthened the incline to Centennial's forecourt.
- Petit side of the gym: removed the stair and two planters, added a plain slope down to the gym.

## 2026-12-29: door block beside the shed
- The three-door utility block now runs north-south beside the steps, doors facing the shed.
- Removed the OPEN COURT sign, which showed as a black bar from behind.

## 2026-12-29: President's Flat is three floors
- Ground: Guidance Office, door facing the AVCC entrance. Middle: nursing classroom, own door level with the covered walk. Top: President's Flat, outside stair up from the covered walk.
- First flight of the stair to Guidance is now open treads so the door shows; AVCC raised three steps.

## 2026-12-29: stair beside the door block
- Moved the block's stair from behind it to its south side, rising east. Shortened the block to make room.

## 2026-12-29: two flights from the covered walk to CHTM
- Flight 1: walk down to a landing at the Guidance Office door (on the flat's west face). Flight 2: on down toward the CHTM Laboratory.
- At the bottom, to the right (west): stair up to Roblee Hall 2F and, beside it, stair down to the gym. Roblee's lower floor now starts past that passage.

### 2026-12-29: Welcome apron, Centennial outer wall, shed stair
- Filled the wedge between the Welcome incline, hill and covered walk with a flat apron and one slope.
- Moved Centennial's arched window wall out to the hallway's outer edge; the hallway is now inside.
- Extended the utility block stair up to a landing on the Masa covered walk.

### 2026-12-29: Guest house slope, driveway extension
- Added a smooth slope with rail beside the guest house stair, on the driveway side.
- Extended the driveway from behind Masa: one branch through the car exit, one down to the open court.

### 2026-12-30: Real Map button
- Added an OpenStreetMap embed panel with attribution. Pin is 11.5755, 122.7521 (from a Wikipedia mirror; confirm on the map).

## Next development cycle: OpenStreetMap integration

**Status:** Step 1 done: "Real Map" button showing the OpenStreetMap embed (loaded in the visitor's browser). Aligning OSM geometry with the 3D models is still to do.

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
