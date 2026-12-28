# Empire City | BCUS98119 | 25 December 2026

## Native selectors checkpoint

Empire Selectors 99 (local evidence) · Coverage audit (local evidence) · Selected links and command errors (local evidence) · Gap samples (local evidence)

The reopened project has 722 meshes and 14,747,769 visible faces. Of the 4,020 newly visible textured faces, 2,140 have direct draw support and 1,880 have spatial support. Previous Review objects remain hidden. Their gate_class face attribute records 0 for unconditional at this test, 1 for threshold, 2 for state mask with threshold and 3 for forced exclusion. Read gate_bytes as an unsigned big-endian word packing link bytes +6 through +9. The three populated classes cover 15,492,444, 6,805,628 and 227,440 hidden faces respectively. Passing one gate does not prove final visibility.

**Engine evidence.** Targeted PowerPC analysis used a read-only project copy. No whole-program analysis was run.

Mesh initialization (local evidence) traverses 10-byte links, masks +4 with 0x1fff and distinguishes 80, 96 and 112-byte section ranges. Bit 15 of the first big-endian halfword forces the flag-setting branch. Bits 11–14 select a mask. Zero bypasses the mask test and 2 remaps to 14 before intersection with the low state nibble. Add the instance offset to byte +9 modulo 256. Interpolate the endpoints at +6 and +7 with integer weights z and 256−z on the minimum and maximum respectively, then shift right eight. Compare the threshold with the global level and z with the inclusive +8 cap. Descending endpoints invert this combined result. Failure calls 0x1122c0 (local evidence) to set 0x40. Proxy traversal (local evidence) uses a related test at +8 and the high nibble of the word at +68. Keep the distinct masks separate. [Python implementation](https://github.com/fabiandolecki/inFAMOUS-Empire-City-Tools/blob/main/tools/ec_gate.py)

0xa1498 (local evidence) sets +0x6878/+0x687c. 0x12a390 (local evidence) reads state at +0x30 of a 64-byte record. 0x12bb28 (local evidence) uses a scalar path for state 1 and 1.0 otherwise. TOC 0x78bf78 resolves the level multiplier to 255. The nine captured hero links use selector 1. Positive C18 merged observations allow 1,947 level/offset combinations under a common-offset model. These captures do not identify the actual per-instance offset, prove an unobserved opposite state, or establish a distance-based LOD switch.

**Batch reconciliation.** Following cell proxies into core and including StopLightData resolved 217 commands. A layout override was reset after one package. The isolated retest validated 72 more cutout descriptors in 44 cells, of which two C18 placements match 14 commands. All 231 additions satisfy the prior tolerances. The total unique non-calibration count is 10,506. Each of 34 ambiguous commands maps to one of three exact station duplicate pairs already collapsed in Blender. Original ordinals remain ambiguous. Of 297 still unmatched commands, 186 are light_on, 91 are tire draws and 20 are signs. Tire translations do not repeat from the first frame within 0.05. The signs miss by about 1.08 units despite compatible bases. No offset was fitted.

**Surface evidence.** Core Hex_Wide_Edge_F supplies ROAD sections through C10 root 877 and related A21 and C3 placements. Only direct draws or links with an unconditional mesh gate and a proxy center within 10 units of a nearly horizontal face were added. Read-back resolved 31 C10, 12 C3, 10 A21, two C9 and one B27 samples. The remaining 19 C10 samples belong to proxy section 259184. Citywide 561 remain beyond 100 units.

**Replay.** Use the existing per-frame and linked caches. Run Python scripts ec_residuals, ec_core_graph --base, ec_core_graph, ec_cutout_retest and ec_gate under tools. Run ec_graph_support.py with factory-startup Blender. Run python tools/ec_gate_selection.py, then ec_gate_blend.py on Runtime in a fresh output workspace, ec_gate_check.py on Selectors and python tools/ec_selector_audit.py. Retain the original linked manifests because the face indices refer to that immutable ordering. All 34 offline regressions passed.

## Runtime evidence checkpoint

Empire Runtime 99 (local evidence) · Audit (local evidence) · Remaining sample results (local evidence)

Blender 4.5.17 reopened and checked 715 meshes, 37,271,897 faces, 14,743,749 visible faces and 5,162 packed images. The increase over Connected is 73,531 visible faces. Evidence collections contain 919 newly observed linked placements, 65 corroborated placements, 101 gurney links and one nested station fixture. Of the former 22,595,989 Review faces, 22,525,512 remain hidden. No proxy faces were inserted. All earlier blends are retained.

**Draw evidence.** Target 19 and 23 vertex programs include a second position path. Multiply the input XYZ by constants 256–258, add 259, then apply 263–266 to the intermediate XYZW. Require the executed register chain, exact ILNK position and index spans, bound addresses, stride, camera agreement and a unique placement within the tested set. Reject translation error at or above 0.05 and basis error at or above 0.0001. The linked pass adds 6,255 commands across 931 placements. A second pass accounts for 907 station, 679 gurney and seven fixture commands. There are 528 further unmatched and 34 ambiguous second-pass candidates. Other shader families remain outside this test.

**Original 28 misses.** Core wrapper 25058400, component 25061536 GURNEY_OBJECT, links 97–100. Fit one frame's pCube1 command to recover a common parent in C18 space, then freeze it. The rail uses matrix 41 and the other three links use 40. All 27 held-out observations fit, maximum translation error under 0.00086. Omitting the links misses by over 24 units. The other 97 links each have seven additional matches. This establishes the captured pose only. A native spawn or movement rule has not been identified. The disjoint count is 2,400 previous plus 7,848 new two-stage matches plus 27 held-out commands, totaling 10,275 excluding calibration. Repeated views are counted separately.

**Visibility limits.** Within Review, all 15,976 links with word 0 equal to 0x0800 form good/evil poster pairs at identical transforms. The high byte at +6 is 0 for good and 114 for evil. All seven frames match good at nine sites. Only those sites were promoted from that group. Word 0 equal to 0x1000 identifies 8,671 gang atlas links. These are data correlations. The native condition selecting a variant remains unknown. Other flags, layered shaders, lighting names and unresolved meshes have separate hidden collections. The known LOD6 bridges retain their earlier preview settings. Upper section bits alone do not demonstrate a distance switch. Per-face camera_mask uses frame order and conservative bounds. 51 newly matched submissions lie outside the estimated frame bounds, so neither this mask nor draw absence implies inactivity. The cached Ghidra PACK trace lacked a renderer handoff and the live backend was unavailable.

**Gaps.** Of 776 samples, 23 already had nearby visible geometry from another object and 136 more passed after additions. The reopened file leaves 617 beyond 100 units. All six A32 samples now pass. Four are simplified rail undersides with three proxy corners within 10 of the same linked mesh and center residuals near 65. Two coastal samples agree with post 4295 through corner and edge tests plus collision within five units. This is sampled spatial coverage, not proof of complete terrain. No blanket state change was applied.

**Replay.** From aftershock-mod, use Python tools ec_gurney, ec_visibility, ec_extra_draws, ec_two_stage and ec_secondary. Run tools/ec_remaining.py in background Blender on Connected, then python tools/ec_review_class.py. Run tools/ec_runtime_blend.py on Connected in a fresh workspace and tools/ec_runtime_check.py on Runtime. Run python tools/ec_runtime_audit.py and python -m unittest discover -s tests -p "test_ec*.py". All 29 tests passed. Evidence and model IDs reside in reports/empire/scene/unified. The builder refuses to overwrite the Runtime blend.

## Connected city | 2026-12-25

Open Empire Connected 99 (local evidence) · Coverage audit (local evidence) · A32 samples (local evidence) · All sectors (local evidence)

Blender reopened 280 meshes with 37,268,843 faces, 14,670,218 visible and 5,162 packed images. The visible increase over Unified is 917,714 faces. The hidden Review collection contains 22,595,989 faces with unresolved visibility. Its meshes replace the earlier inferred batches. The intermediate station build (local evidence) isolates the railway changes. All source and prior export files were retained.

**Native shared streams.** Two C18 deck draws located complete position, attribute and index spans in core. Their pointers occur together in the second ILNK chunk. At chunk start +16 plus the big-endian length at +4, read two u32 counts N and K, then N local and K external 16-byte identifiers, N groups of four u32 pointers and K u32 references. Each external reference targets descriptor +52. Join by identifier to the 1,843 core groups. The third pointer is a sentinel. C18 0x122c70 and 0x124710 are independent regression anchors. The identifier algorithm is unknown.

Across regular cells 34,064 references include 106 outside the decoded tables. Of 33,958 descriptors, 33,446 passed shader layout, vertex bounds, UV and index checks. 440 shader layouts and 72 bounds failures remain excluded. Link traversal preserves every prior local instance. Of 95,951 inferred placements, all transforms agree and 2,800 stream assignments changed. Three prior placements pass the visible gate, 246 are duplicates and 95,702 remain hidden. Across the expanded set, 654 exact repeated stream, material-pointer and transform rows were suppressed and 561 alternate links excluded. Unverified visibility is distinct from missing data.

**Cross-cell results.** The direct join resolves all 1,677 regular-cell candidates. Another 91 exceptional-cell identifiers match core without assigning world coordinates. Of 159 external candidates that had unique donor bytes and matching material metadata, 35 differ from the native stream spans. Do not substitute by bounds or material alone.

**Evidence for visibility.** The five station roots use OIDs 46358 and 53944. Their paired platforms have independent proxy support. Nested station and stair components also fit C18 captures. 120 duplicate station links were skipped. Outside these station structures the new linked meshes show only 87 exact draw placements and 914 static instances supported by an original gap sample within 10 units of a face with absolute unit normal Z above 0.9. Proxy support establishes spatial agreement only. It cannot determine runtime switching. Face IDs index stations.json by root or linked/CELL.json.gz instances by sector under reports/empire/scene/unified. The separate placement.json.gz records selections and duplicate IDs.

The seven frames retain 1,344 prior non-anchor fits. Station traversal adds 455 and the native link scan adds 601 across C10, C14, C15, C16 and C18 after excluding overlaps. These 2,400 fits include repeated views. Four additional commands per frame match streams without unique placement. These concern Rails1, pCube1, pCube12 and polySurface4, separate from the earlier resolved sign and light commands.

**Surface read-back.** No adjacent visible mesh accounted for an original A32 sample within 100 units. The station roof reduced section 296720 triangle 453 from 925.56 to 11.91 units. All 244 A32 collision-supported samples are now within 100, including 171 aligned with missing deck bounds. Of 334 samples, 263 are within 10 and six remain beyond 100. Across 99 sectors the original 10,340 gap samples fell to 776. This measures centers against the corresponding sector and its visible additions. It does not measure missing land area. No surface was synthesized.

**Replay from existing caches.** Use Python scripts in tools in this order. Run ec_cross.py, ec_stations.py, ec_core_draws.py, ec_deck_capture.py, ec_linked.py and ec_core_draws.py --linked. Run ec_probe_a32.py on the earlier Unified blend. Use factory-startup Blender for ec_station_support.py and ec_link_support.py. Run ec_station_blend.py on Unified, then ec_check_unified.py on the station file and python tools/ec_coverage_audit.py. Run ec_connected.py on the station file, ec_verify_connected.py on Connected and python tools/ec_connected_audit.py. Builders protect existing filenames. Use a separate workspace to rebuild. The initial texture expectation omitted 2,636 hidden broken bridge faces. Counting these separately fixed the audit. Reopening, UV, material, mesh and face-ID checks passed. All 23 offline tests passed.

## Unified checkpoint | 2026-12-25

Open the unified Blender project (local evidence) or inspect its read-back audit (local evidence). The original three views remain available below. The unified view opens with all 99 static sectors, four wall lights and nine LOD6 bridge components visible. Five broken bridge components and the inferred core placements are hidden in separate collections. Enable the monitor icon to inspect them. Several core placements represent mutually exclusive states. Do not treat the full object count as one runtime state.

* Blender 4.5.17 reopened 213 meshes with 28,120,358 vertices, 21,066,030 faces and 5,133 packed images. Of 13,752,504 visible faces, 13,478,869 have a base-color texture. Including hidden collections, 20,775,053 faces have textures. UVs, material indices and mesh validation passed after reopening. Filtering in float32 mesh coordinates removed 5,268 zero-area and 58 duplicate index triples before assigning face IDs. Coincident surfaces with different indices can remain.
* EMPIRE wrapper 2152864 slots 15–28 use ordinary component ancestry and link matrices. Their 14 sections (local evidence) have stride 24, UV +20 and eight primary textures in EMPIRE itself. 12,834 faces survived. Intact visibility is a preview choice. Bridge activation and full-detail moving spans remain unverified.
* Shared evidence (local evidence) stores the per-cell supplemental rows as [local offset, core offset, proxy path, component, link, baked matrix]. Shared and Lights face IDs index these rows. Sector IDs index the original manifests. Core streams extend past the material heap into the large following chunks. Match OID, triangle count, exact six bounds floats and vertex count, require a single stream tuple among supported candidates, then check shader, UV, bounds and indices. Across regular cells 5,401 descriptors passed, 113 were ambiguous and 28,444 lacked a supported match. A32 0x155570 maps to core 0xf27a90 with 189 vertices, 160 triangles and 117 placements. These inferred streams lack direct draw confirmation. The 95,951 inferred placements contribute 7,310,890 hidden faces. Core materials are approximations.
* All 28 prior misses fit within the original limits across seven saved frames. Worst new position error was 0.003724 or less and basis error below 0.00000037. C18 [568,37] component 1872896 has two command blocks at +200/+216 whose trailing vectors agree and negate the referenced pivot at +224. Applying the inverse trailing translation lifts the sign 259.820007 units. Links 15 and 1 are observed. Extending that correction to the other 23 links is inferred. Resource 11411 uses C18 [567,510–513] via parent slot 0 and core component 26501472. Its base section matches the A16 candidate position and index bytes. Paths 510 and 511 explain the light misses. The earlier 1,316 accepted draws are retained, giving 1,344 non-anchor fits. Original validation JSON remains unchanged.
* Surface survey (local evidence) compares base proxy triangle centers with the corresponding sector using a Blender BVH. Area at least 10,000 and absolute unit normal Z at least 0.95 yielded 30,823 samples across 96 of 99 cells. 13,721 were within 10 units and 10,340 beyond 100, including 334 in A32. Roofs, neighbouring meshes and LOD simplification can explain gaps. No synthetic terrain was inserted. The cross-cell survey found 1,768 null-buffer occurrences with a matching descriptor key in another or the same cached cell across 111 packages. Overlap with core and stream uniqueness remain untested.

### Reproduce the additive build

Run from aftershock-mod with the original caches already present. The builder refuses to overwrite the unified blend. Use a fresh output name for another build. The 18 tests include four new checks against the saved evidence and reopened audit. Blender reported a user extension cache permission warning during creation. It did not affect read-back.

```powershell
python tools/ec_bind_city.py
python tools/ec_shared.py
python tools/ec_bridges.py
python tools/ec_gap_survey.py
$b = 'vendor/blender-portable/blender-4.5.17-windows-x64/blender.exe'
& $b -b --factory-startup --disable-autoexec --python-exit-code 1 -P tools/ec_unified.py
& $b -b --disable-autoexec exports/empire/scene/Empire_Unified_99.blend --python-exit-code 1 -P tools/ec_check_unified.py
& $b -b --disable-autoexec exports/empire/scene/Empire_Unified_99.blend --python-exit-code 1 -P tools/ec_surface_gaps.py
python -m unittest discover -s tests -p "test_ec*.py"
```

## Historical checkpoint | 2026-12-24

## What to open

The distant model gives the clearest view of all three landmasses. The static model uses locally decoded sections from all 99 regular cells. The five-sector file preserves finer inspection detail. Each file was reopened with Blender 4.5.17 and its mesh, vertex, face and packed image counts checked. These are separate research views, with incomplete geometry and approximate materials.

| File in exports/empire/scene (local evidence) | Contents |
|---|---|
| Distant city (local evidence) | 2,810 base sections, 97 packed Noon,on atlases. 893 translated instances hidden separately. Preview (local evidence) |
| Five detailed sectors (local evidence) | Starts at A32 (local evidence). Also A16, C14, C15 and C18 at their own coordinates. 10,929 primary visual instances, 244 alternate and two imposter objects hidden. 10,933 textured objects including hidden states, 467 packed images. 887 merged collision objects hidden. |
| Static city (local evidence) | One untextured mesh per regular cell, 20,716,371 vertices, 13,743,760 faces. 176,558 source section instances. 385 MB. The separate 12 exceptional grid rows have no assumed placement. |

Use the Outliner to enable the monitor icon for a sector's collision collection and enable viewport overlays for wire inspection. Frame a selected object with Numpad Period. Transformed mesh coordinates retain native units and +Z up. The lighting, shader effects, visibility and choice of undamaged objects are preview choices. No repeated copies or missing bridges were hand-placed. Review renders show the three landmasses, road loops, gaps at crossings and missing pier surfaces in A32. No water surface was added.

## Findings and experiments

**CONFIRMED within tested data.** The catalogue (local evidence) reuses 2,296 PSARC entries, 10,036 wrapper occurrences, 1,552 shared wrapper identities and the legacy 25,694 section inventory. The stored digest matches uppercase path MD5 on all 2,296 names. The two manifests belong to the same title. Indexed reads of 21 install1 and 90 install2 cell entries yielded 1,114,740,984 bytes matching all prior SHA-256 values (local evidence). Verified copies are reused on subsequent runs. No archive write, RPCS3 launch, save change or new gameplay took place.

**CONFIRMED structure.** A second pointer at wrapper +48 can be null when its count at +52 is zero. The old mandatory end check missed valid roots, including B31 and B33. All 111 root descriptors now parse, with 50,531 records across them and 190,892 including nested arrays. B100 contributes zero root rows. The five focus cells have 4,518 finite orthogonal root bases at BE +20. Moving the field to +16 or +24 gave 6 or 0 matches. Little-endian at +20 gave one. Layouts (local evidence) give field widths, offsets and evidence. Names for classes use manifest index 4580 + tag as a lookup lead.

**CONFIRMED on sampled render paths.** For a column vertex, apply the 3×4 link affine, component scale, quaternion and translation, component ancestors, then each enclosing proxy from innermost to outermost. Proxy linear part is the transpose of the stored 3×3 for column multiplication. Equivalently use row point times stored basis plus translation. Add the regular cell center once. Merged geometry enters at sector root. Its individual sections still require their own links. A32 merged component 0x126480 links 4,763 rows, 3,013 matrices and 468 section descriptors. A32 overall now has 536 supported sections including all 271 legacy ones. Merged geometry and resource instances are separated. Preserve scale, reflect winding for negative determinants and avoid GLB axis conversion when using raw XYZ.

**Runtime validation.** Seven saved frames, including historical edit tests, give 1,435 eligible 1280×720 target-19 draws with a recognized shader chain and exact index and position spans in at least one of five source files. Anchor C18 Hex_K #578, section 2150832, matrix 0 supplies a common local-to-clip camera per frame. Invert its x,y,w spatial block to avoid nearly redundant z,w. Exclude all 91 anchor-family draws. Exactly 1,316 other commands have one candidate below 0.05 native translation and 0.0001 Frobenius linear error, with worst translation 0.004133 or less. This includes C14 and C15 from the same camera. These are repeated views, not 1,316 independent buildings. The baseline section 1510800 resolves to four placements. Command 181801 selects matrix 406. The 28 misses repeat two gas-station sign and two wall-light commands per frame. The sign misses vertically by about 259.82 units. No invented correction was applied. Draw evidence and controls (local evidence)

**A32 test.** Command 94929 shares source bytes with both WF_BFP_G_1001 copies. In C18 coordinates its translation is 0.00253 units from C18 #568 and 60,619.98 from A32 #870 after grid placement. A32 #870 has independent support from the distant geometry comparison (local evidence). Of its cell's unique proxy vertices, 5 lie within 0.1 and 45 within 10 units of that building's decoded detail vertices. Raw, transposed and missing-grid controls give 1, 0 and 0 within 10. A32 #878 gives 21 versus zero in all three controls, with no sub-0.1 coincidence. C18 #567 gives 270 versus zero. C15 #761 has no near hits and remains unresolved. These tests do not locate every foundation corner.

**World layout.** EMPIRE CID_HexMapData at payload 0x4bd0 has a +0x1f0 descriptor to 111 rows at 0x504d0. The 99 regular centers agree with X = 10500q, Y = 3500√3(q+2r), Z = 600×level to within 0.0052 units. The 227 neighbour pairs (local evidence) describe geometry. Seams (local evidence) support 37 road coincidences within 0.1 across C14, C15 and C18. Warp locations failed this test. Bridge records (local evidence) support A6–B39, A21–C13 and B37–C3. A/B/C are useful groupings. District names, the playable origin, metric scale, load triggers, unloads, distance cutoffs and residency remain unverified. Saved requests touch eight distinct cell starts. Ghidra MCP was unreachable at loopback port 8080. The previous targeted PACK/list trace lacks evidence for specific streaming functions. No database names were changed.

**Distant geometry and materials.** EMPIRE proxy (local evidence) uses 16-byte XYZ + half2 UV records with section centers. All 41 instance matrices are identity or translation. The OBJ (local evidence) preserves all 191,920 indexed triangles including repeated copies. Blender validation on 16 meshes removed 325 faces, leaving 191,595 including hidden copies. Static Blender output has 52 fewer faces than the 13,743,812 input triangles after index filtering and validation on seven meshes. Use native manifests for source-level comparisons.

Variant data (local evidence) show 1,998 texture entries, 111 cells × nine named times or conditions × on/off. 97 cells have 18 distinct mip-zero payloads each and 14 have one each. Shared geometry with distinct textures is supported. Runtime switching and the meaning of on/off are open. Mip-zero PNGs are separate from source XPPs. Material checks (local evidence) give 562 candidate sections matching position, index, UV and primary texture data in 1,019 commands. C18 PRIVATE PARKING uses 0x16cad0, OID 69392, stride 16 and UV +12. A16 OID 12790 belongs to 0x169db0. Fixed strides explain some prior UV errors. Use (u,1−v) in Blender. Specular, decal blending, alpha, normals, tangent packing, colors, atlas transforms and shader behavior are not fully reconstructed.

**Collision.** [Separate findings](EC_COLLISION.md) and layout (local evidence) cover 112-byte records, planes, edges and face reconstruction. Five merged exports contain 53,106 faces including 8,527 implicit closures. 499 planes were omitted. An independent A16 template transferred to 48 held-out hulls within 0.000732 units. A32 #870 has embedded resource collision. Its 19 records include different states and remain in separate local JSON. The whole census survey (local evidence) recorded 50 confirmed, 54 partial and seven failed sector parses under its structural checks.

**PARTIALLY CONFIRMED coverage.** All cells (local evidence) yield 44,923 supported descriptors, including 19,620 additional and 391 omitted relative to legacy. 34,656 descriptors have no local buffers. Six component tables with secondary ranges or out-of-range links were quarantined. Missing proxy visits can include merged or nonvisual resources. They are not counts of missing buildings. The compressed manifest instance tuple is [section offset, proxy index path, component offset, link ordinal, matrix index, preview group, row-major 3×4 sector matrix]. Path [-1] means merged. Blender detail objects retain source keys. Static meshes have a manifest_instance face attribute where validation preserved face order and count.

## Reproduce from aftershock-mod

Use the existing Python, NumPy, Pillow and portable Blender. Commands use local supplied files. The first cache build reads the selected archive members by TOC. Generated outputs live under staging/empire, reports/empire and exports/empire. Preserve any user-edited blends under another name before rebuilding.

```powershell
python tools/ec_catalog.py
python tools/ec_catalog_proxy.py
python tools/ec_sources.py ALL
python tools/ec_materials.py --all-slots
python tools/ec_material_imposters.py
python tools/ec_material_capture.py
python tools/ec_collision.py
python tools/ec_collision_alignment.py
python tools/ec_collision_embedded.py
python tools/ec_collision_survey.py ALL
python tools/ec_scene.py ALL
python tools/ec_capture.py --frames 0 1 2 3 4 5 6
python tools/ec_validate.py
python tools/ec_landmarks.py
python -m unittest discover -s tests -p "test_ec*.py"
$b = 'vendor/blender-portable/blender-4.5.17-windows-x64/blender.exe'
& $b -b --factory-startup --disable-autoexec --python-exit-code 1 -P tools/ec_blender.py -- proxy --variant Noon,on
& $b -b --factory-startup --disable-autoexec --python-exit-code 1 -P tools/ec_blender.py -- focus
& $b -b --factory-startup --disable-autoexec --python-exit-code 1 -P tools/ec_blender.py -- city
& $b -b --disable-autoexec exports/empire/scene/Empire_Static_99.blend --python-exit-code 1 -P tools/ec_review.py
& $b -b --disable-autoexec exports/empire/scene/Empire_Distant_Noon_on.blend --python-exit-code 1 -P tools/ec_review.py -- Distant
& $b -b --disable-autoexec exports/empire/scene/Empire_Detail_A32_C18_C14_C15_A16.blend --python-exit-code 1 -P tools/ec_review.py -- A32
```

Fourteen targeted tests passed. Blender warned that it could not write the user extension cache. Saved files reopened successfully. The original project Markdown snapshot is in backups/empire-start-20261224. The previous Blender diagnostic and original tools are unchanged.



