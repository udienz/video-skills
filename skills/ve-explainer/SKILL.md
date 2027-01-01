---
name: ve-explainer
description: >
  Plan an audience-first, understanding-first educational explainer video: scientific
  explanation, compelling narration, scene plan, art direction, object and environment
  requirements, choreography, engine capability selection, continuity and
  review. Use when asked to explain a concept, process, mechanism or
  transformation as a video, storyboard, narration script or animation plan
  for any topic, language, aspect ratio or duration. Works with any host;
  follow a host contract when one is supplied.
user-invocable: true
---

# VE Explainer

## 1. Skill description and activation conditions

Understanding-first explainer planner for lesson, visual storytelling, meaningful motion and capabilities; generates no media, assumes no host, renderer, provider, API or layout. Covers any topic, process, mechanism, transformation, comparison or scientific relation, language, ratio or duration; outputs video, storyboard or scene/narration/visual/motion plan.

Host contract (fields, limits, catalogue, engines, renderer) wins; map intent into it, else use section 5 generic plan. No assumed adapters/files; with an unreachable user choose a conservative default, record it and continue.

### Package loading and conditional routing

Read `SKILL.md` always; read each selected reference once before scene planning, not per scene. Resolve paths one hop from the skill directory; never load unselected modules.

| Select module | When needed |
|---|---|
| `references/visual-explanation.md` | All explainer plans; choose visual functions, perspective, continuity and review before selecting representations |
| `references/audience-first.md` | Shorts, Reels, TikTok, short social explainers, or explicit audience-retention/engagement goal |
| `references/2d.md` | 2D scene or layer |
| `references/2.5d.md` | 2.5D or moving depth layers |
| `references/3d.md` | 3D object, volume, terrain, rig or mechanism |
| `references/adaptive-hybrid.md` | Multiple representations, hybrid or mixed engines |
| `references/motion-and-animation.md` | Subject, material, environment or layer motion |
| `references/materials-and-textures.md` | Object identity, material or finish |
| `references/lighting-and-rendering.md` | Lighting, shadows, composition, setting or render |
| `references/motion-3d.md` | 3D/2.5D/hybrid motion or organic templates |
| `references/materials-3d-optics.md` | 3D/2.5D/hybrid materials or surface/optics |
| `references/lighting-3d-optics.md` | 3D/2.5D/hybrid lighting or optical effects |

Pure 2D loads `SKILL.md`, `references/visual-explanation.md` and its four common route references (`references/2d.md`, motion, materials, lighting), plus `references/audience-first.md` when its independent editorial condition applies; `-3d`/`-optics` supplements load only for 3D, 2.5D, hybrid/multi-representation plans or explicit detail need. Missing, unreadable or escaping module means corrupt package: stop and report, no silent fallback. If optional scripts/tests cannot run, apply section 13 manually and state no automated check ran; never fake execution.

## 2. Core mission

An explainer earns attention by making one worthwhile question irresistible and then teaches one thing the viewer can later explain. Prioritize a truthful, compelling premise, spoken delivery and progressive revelations before visual complexity; cut even true facts that do not serve the viewer's question. **Understanding-first rule:** choose the visual that makes each new fact or causal link easiest to understand, then choose meaningful motion, not the other way around. Show an observable phenomenon early when appropriate, isolate the relevant object, reveal hidden structure, demonstrate causality, and return to the result when useful. These are functions, not a fixed scene template. Motion supports the narrative rather than dictating it. Do not optimize for views by inventing drama or weakening scientific accuracy. **Motion-first rule:** narration about process, mechanism, movement or transformation must show it happening through meaningful object/material/environment/layer change in cause-then-effect order; explanatory motion beats unrelated stills. Stills fit documentary evidence, establishing views, conclusions or motionless comparisons. Zoom, pan, captions and transitions alone are not mechanism animation; no decorative motion. Each scene binds subject, representation, environment, assets, view, start/end states, beats, capabilities, optional engine, factuality and limits.

## 3. Scientific and factual accuracy

- Verified facts only (brief, approved sources, host context); never invent numbers, dates, directions, causes or consequences; state a fact gap rather than guess. Narration, picture and beats teach the same parts, order and direction; a wrong mechanism fails.
- Keep uncertainty ("usually", "can", "does not always") in words and visuals; never make a conditional certain. Separate documentary evidence from labelled conceptual or illustrative reconstruction; when a genuine likely misconception exists, show why it is wrong.
- Use authentic evidence for real places/events; cutaway, cross-section or exploded view for mechanisms; shared baseline for quantity; diagram for abstract relation.
- Check facts before narration/beats: numbers, magnitudes, dates, identities, direction, cause, order, dimensions, units, frames and each angle's reference line/plane. Safety/health advice must not delay action until an official alert or one visible sign. Narration, image, labels, geometry, motion and objective must agree.
- Disputed claims: separate verified correction, uncertainty and harmless simplification; verify via approved sources if accessible, correct only when supported, record corrections if requested. If unverifiable, state uncertainty (one targeted question if possible, else conservative assumption); never assert false or dangerous claims as fact. No internet/admin/QC gate; repair the draft and record remaining uncertainty.
- Compare before/after; name each angle's reference line (e.g. tilt from plane normal, not the plane); state positive/negative direction; keep conditional processes conditional. Official-instruction safety advice must also give immediate protective action for natural warning signs; never imply waiting for an official alert.
- Before scenes define central question, one-sentence takeaway, viewer curiosity (and a genuine misconception if relevant), causal chain and physical states; a mechanism also needs initial state, trigger, intermediates, observable changes, result and exceptions; never skip a needed intermediate (A causing C without B is incomplete).

## 4. Narrative construction

- Co-plan the visual promise and spoken script before finalizing narration in spoken language: one idea per sentence, one breath, each adding cause, result or needed fact; don't narrate what the picture already shows unless adding reason or consequence.
- Choose an opening based on the topic: surprising observable result, genuine paradox, familiar experience, prediction, scale comparison or wrong guess if one actually exists. Show the subject and promise of explanation immediately; never put the answer over unrelated scenery or invent a misconception. For short social videos, plan the first frame and first spoken sentence before the remaining scenes; lead without greeting, branding, generic setup or textbook definition. Aim to establish curiosity in the first 1–3 seconds and provide a substantive clue or partial answer within roughly 5–10 seconds, adapting to the subject and host timing; these are editorial heuristics, not platform thresholds.
- Build a chain of progressive revelations: hook -> first meaningful answer -> necessary mechanism -> consequence or evidence -> satisfying payoff. Do not withhold the whole answer until the end, repeat the hook, or add filler to prolong suspense. Keep the cause-effect chain to about five links where possible; merge, use one example, drop the weakest. Each scene advances understanding or resolves a specific viewer question; motion alone is not a new revelation. Use natural spoken language appropriate to the audience, including everyday Indonesian for Indonesian narration, rather than translated article prose.
- Comparisons share frame, scale, colours and orientation until visibly different; threshold/size/count uses one baseline; a real example follows the rule and says which side it shows.
- Close by delivering the promised answer in a memorable sentence or visual result; add a practical/safety note if relevant. Optional natural engagement can use a genuine prediction or thought-provoking question related to the explanation; never require engagement, use repetitive sales CTA, artificially loop, or delay the payoff. Use video language for labels, screen text and narration; recurring names stay consistent; numbers read as spoken; labels short. Respect requested duration/word budget; choose the shortest duration that delivers the complete explanation if the host leaves it open. Do not enforce a universal Shorts length, fill an upper bound, delete necessary causal links or rush speech. Prefer measured voice-specific timing; without a rate estimate assume 1.8–2 words/second and mark it an estimate.

## 5. Scene planning

Before scene allocation, read `references/visual-explanation.md`. Sketch the viewer's question, information gain, visual function, focal object, causal state change and continuity anchor for each beat; merge beats into scenes where appropriate. Map these decisions into existing fields, not a new payload. Choose representation (2D, 2.5D, 3D, footage, still) only after deciding what the viewer needs to see. A justified still or uninterrupted authentic evidence is valid when no mechanism is being animated.

| Scene type | Required visual behavior |
|---|---|
| Mechanism | Animate parts and interaction |
| Process | Stages and transitions |
| Transformation | Initial -> result change |
| Comparison | Animate the difference |
| Spatial relationship | Motion/camera/relation changes when needed |
| Documentary evidence | Authentic still/footage |
| Establishing context | Still if sufficient |
| Conclusion | Motion optional; keep result |

Mechanism, process or transformation must not rely solely on a static image.

| Explains | View that shows it | Avoid |
|---|---|---|
| Lifting, sinking, layer riding another | Side cross-section | Flat top view hiding lift |
| Sideways sliding | Above or oblique block | Straight side hiding slip |
| Tilt, orbit, axis | Side/three-quarter view, axis drawn | Face-on globe hiding tilt |
| Fluid, pressure, valve cycle | Cutaway through chamber and pipes | Closed housing exterior |
| Successive stages | Left-to-right timeline or same object changing in place | Unrelated panel per stage |
| Route through places | Map from above, few labels | Decorative landscape |
| Differing cases | One frame, same scale/colours/orientation; vertical stack in portrait | Separate scenes or different zoom |
| Quantity/threshold | Objects or height on shared baseline | Number alone or unreferenced bar |

Portrait: keep moving parts and labels in the central band between title/caption areas; stack comparisons vertically. Landscape: use width for timelines/comparisons; host safe-zone rules win. Merge consecutive scenes differing only in background or caption into one scene with change. Keep one anchor present and recognizable: the explained object stays while parts change; what arrived stays while the next enters. Transitions carry an identifiable object, state, relation or explicitly signaled question across the cut; an unrelated fade hides a missing connection. Use a purposeful change of scale, cutaway or modality only when it reveals something the old view cannot. Avoid a new layout per sentence unless the topic moves place or subject.

Unless a host supplies another contract, provide these 15 fields in this order for every scene (hosts may map names/limits; this skill adds no required scene field):

| Field | Required information |
|---|---|
| Scene identifier | Unique name or number |
| Narration | Spoken text |
| Learning objective | What the viewer learns |
| Visual subject | Objects or relationships shown |
| Representation | 2D, 2.5D, 3D, footage or still |
| Environment | Physical or illustrative setting |
| Asset description | Geometry, material, texture, parts |
| Viewpoint | View making mechanism understandable |
| Initial state | Visible before motion |
| Motion beats | Changes, direction, narration cues |
| Final state | Visible after motion |
| Capability requirements | Needed capabilities |
| Engine recommendation | Optional suitable engine/combination |
| Factuality | Documentary, conceptual, illustrative or schematic |
| Limitation | Unsupported or uncertain capability |

## 6. Visual art direction

One coherent visual language across the video from subject, audience and brief; allow different treatments across evidence, schematic, macro and abstract views where informative. Keep identity, semantic colour codes and spatial relations consistent; a purposeful plain isolation background can be better than a detailed setting when it removes irrelevant context. if open, natural stylized treatment with recognizable forms, real materials, plausible light, believable setting, simplified where helpful. Schematic/cutaway keeps true part shapes and layer/material identity; no forced photorealism or expensive detail. Decide once: treatment, material logic, colour roles, line/surface finish and light direction; colour codes/labels keep meaning. Describe objects by identity, recognizable silhouette, proportions, defining components, relationships and needed internal structure; never substitute cube/sphere/cylinder/cone for a complex real object (primitives may build internally, never appear as placeholder). If a viewer cannot name it from a still, be specific or choose a representation that shows it.

## 7. Object and environment requirements

- Describe objects/environments for search, reuse or creation: identity/plain name; recognizable silhouette/proportions; defining components and how they connect/touch/contain; internal structure for cutaway/mechanism; material type, surface texture, finish, identifying colour variation; separate moving parts and interaction points.
- Request separate meaningful parts, geometry and identifiable interaction points: a piston pump names cylinder, piston, rod, inlet/outlet valves, pipes and which move independently; never let an engine infer a mechanism from one blob.
- Put subject, materials, surfaces, setting, light and forbidden elements in Environment/Asset description; movement in Motion beats. No code, renderer settings or asset filenames unless host allows.
- Mechanism/process assets need clear pivots/contact surfaces and internal view to see change. Documentary scenes describe real subject/place/time; a similar substitute is not evidence.

## 8. Motion-first choreography

Per process state moving/fixed parts, start/end state, direction, relative speed/duration, trigger, visible consequence, narration phrase and adjacent beat. One beat = one visible change of one part in one direction, not a caption change; cause precedes effect and narration order holds. Continuous motion keeps part names, starts where previous beat ended, uses a fixed reference, names intermediate checkpoints visibly, states layer order/occlusion; keep camera/fixed references still unless narration calls for change.

Only moving parts get beats; no "stays"/"does not move" beat and no invented motion for a condition. Cue at change words or just before; key results land; each change gets its own words; split sentences hiding two changes. Beyond host limits split scenes sharing anchor/view. State fixed parts, pivots/axes and contacts; never whole-object rotation as mechanism motion. Continuous-contact parts move together; one-way/directional parts stay consistent per stroke (a valve that must close starts closed unless its cue opens it). If flow/deformation/field cannot be simulated, animate a separate labelled illustrative layer without implying simulation. Quantify only when sourced or marked illustrative.

Fake motion (zoom, orbit around stationary mechanism, text, crossfade, decoration, background movement) never replaces subject motion. Short-form scenes: meaningful event about every 2-4 s when appropriate; one focal subject; review unexplained gaps over ~4 s, but allow observation time when it advances understanding. Do not force a cut or motion solely to meet a timer. Full rules, beat patterns and examples: `references/motion-and-animation.md`; 3D/2.5D/hybrid: `references/motion-3d.md`; cue/end timing: section 11.

## 9. Engine capability selection

Engine-independent, capability-aware: name capabilities per scene; recommend engines only when useful; never require all engines, assume one installed or promise unsupported capability. Specify generic behavior (move part about pivot, translate layer, clip to boundary, reveal region); invent no API/flag/field/primitive. Decide per scene and record in Representation, Engine recommendation, Motion beats, Limitation:

1. **Objective and causal change:** what must be understood and which state changes; none means establishing, evidence or comparison, not mechanism.
2. **Representation and view:** 2D for diagram clarity, 2.5D for independent layers/depth, 3D for shape/volume/spatial relations/joints; hybrid allowed. View exposes moving parts. Load matching module, adaptive-hybrid for multiple representations/mixed engines, and section 1 supplements.
3. **Asset reuse:** licensed detailed asset over generic primitive; procedural creation only when supported and none fits; keep moving parts/layers separate and consistent.
4. **Required capabilities:** only shape, mesh conditioning, surface/material, terrain, parts/rig, layers, composition/render; fewest engines supplying a need (one or none valid); record capability/artifact/prerequisites, no forced chain.
5. **Action beats:** initial state, trigger, moving element, direction/axis, target/final state, fixed neighbors, outcome, cue/end marker; explain cause by mechanism, not camera/title/whole-image.
6. **Look and continuity:** recognizable form, material distinctness, purposeful setting or justified isolation, depth planes when useful, consistent light/shadows/scale within related views, one focal subject; 2D material via line weight/shading/silhouette, not photographic texture; no decoration.
7. **Fallback:** preserve objective/causal sequence; without rig use movable cross-section layers, without solver use labelled schematic boundaries/arrows/particles, else record Limitation; never a still, zoom or whole-image move as mechanism.

Guidance lives in selected representation, lighting and adaptive-hybrid modules plus supplements; combinations are guidance, not mandatory dependencies. Optional recommendation names engine/combination and supplied capability, never forcing an uninstalled tool. Detail: `references/materials-and-textures.md`, `references/lighting-and-rendering.md`, supplements; geometry in selected module. Unavailable material/light/style: Limitation and fallback.

## 10. Asset acquisition and reuse principles

Search the catalogue for a recognizable, detailed, licensed object before requesting creation; prefer detailed textured assets over recreation. Check identity, silhouette, proportions, defining parts, material and required movement; convenient but inaccurate assets do not match. If the approved library has the object, use that detailed asset in every scene showing it, described closely enough to match, not a simpler substitute. Request identifying geometry, materials, finish and movement; reuse one requirement and continuity key with the same words for shape, colour, material and size.

Do not name asset files/IDs unless host allows/provides references; host resolves its library. Never fabricate source, licence, credit or asset; keep host-required credits. Do not download, install or generate media unless asked. If nothing fits and creation is supported, request full object/environment description; else use closest supported representation and record Limitation. Reuse unless the object changes state.

## 11. Narration-to-visual synchronization

- Once narration and visual intent agree, place beats on its words: each meaningful change gets words where it happens; no two changes in one sentence and no described change without matching movement. Cause precedes effect.
- Cue at words naming the change or just before; end after words where it finishes. Host cue/end markers use exact narration words; find end after cue so repeated words do not shorten a beat.
- Let key results land; review stretches over ~4 s without something new; short vertical mechanisms change meaningfully every 2-3 s when content allows. A purposeful evidence hold is not filler; do not fabricate a change.
- Beyond host limits split scenes sharing anchor/view; never crowd beats or merge changes. Use supplied measured word timings; else mark cues by exact words and state frame-accurate timing depends on host narration timing.
- Spoken output: reuse final WAV for alignment/mux, verify duration/word timings against script, check intelligibility by listening or accepted speech check. ASR word times are estimates, never forced alignment.

## 12. Visual continuity

Keep one anchor present across related scenes: explained object stays while parts change; what arrived stays while next enters; transitions carry state across cuts. Keep a coherent visual language: treatment, material logic, colour roles, line/surface finish, light direction within related views; colour codes/labels keep meaning. When switching modality or scale, use a landmark, matching orientation, explicit zoom/cutaway or brief label to orient the viewer. Revisit the same asset, view and state where possible to reveal a new consequence instead of resetting it. Reuse one requirement and same words for recurring shape, colour, material, size; position/orientation stay consistent unless visible change explains. Keep view/stage while mechanism continues; change view only when narration gives a reason or reveals what old view cannot. Comparisons and before/after share scale, orientation, colours and baseline. Reject slideshow drift: scenes differing only in background/caption become one scene with change; replace generic landscape behind a fact with the object, comparison or relation. Check continuity in order: anchor, position, direction, light, scale and colour meaning.

## 13. Output review and correction

Review repairs; never blocks. Fix what you can and record open issues. QA note only if host asks: takeaway, wrong guess, per-scene chain link, visible action, assumptions, limits. Read sound-off then screen-off; fix failures before handoff.

Apply the visual-explanation repair pass for every plan; for short social or explicit retention goals also use its optional editorial rubric for diagnosis, never as a separate approval gate or performance guarantee. For audience-facing content also review the title/brief promise (when supplied), first frame and opening sentence, early partial answer, sequence of revelations, avoidable repetition, spoken naturalness and final payoff; revise weak portions within the existing host fields. Do not add an approval gate, mandatory engagement field, publishing decision or unsupported metric; missing Analytics never blocks planning.

Verify sections 3-12: scientific/factual/safety/angle rules, honest evidence labels, representation-appropriate material, view exposing motion, composition/hierarchy, recognizable continuity across modalities, safe labels outside motion, real mechanism motion (not zoom/orbit/text/decoration), one change per beat in cause-then-effect order, exact cue/end words, no unexplained gaps over ~4 s, routed modules, minimal engine fit, credible fallback, each scene proving its sentence, sound-off chain and screen-off sentences.

Mandatory failures: wrong core science, unsafe advice or unsupported fact as certain; missing before/after state, wrong direction/angle reference/sequence, or narration-diagram-label-motion disagreement; mechanism only by still/zoom/orbit/title/decoration; invented capability/API, unqualified runtime claim or noncredible fallback; unidentifiable subject, missing environment or contradictory material; core rule tied to one engine/provider/API/external file; missing scene field or unresolvable cue/end marker. Fix affected scenes; recheck them. Text review or dry run never proves rendered quality or runtime compatibility.

## 14. Capability limitations and fallback rules

Unavailable animation: choose the least complex supported alternative that preserves the causal change: authentic mechanism footage, animated 2D diagram, layered 2.5D, moving 3D parts, or sequential labelled visual states as appropriate. No fixed complexity hierarchy; a static sequence is a limited fallback, not proven motion. If nothing shows the process, record Limitation and summary; never call a static image mechanism explained.

Record Limitation when requested material, texture, lighting, transparency or style is missing (flat colours/vector art, fixed host look); accurate fluid/wave simulation, unrestricted physics/deformation or per-beat camera control is absent; documentary footage/photo is unavailable; or host field/beat/scene limits cannot carry the motion/detail. Name the gap and closest supported honest alternative; never present illustration as evidence or promise frame-accurate sync, photorealism or untested renderer results. Keep fallback when one capability fails; do not stop the task or fix pipeline code.

Offline helpers (local Python permitted): `scripts/plan_validator.py --input plan.json --output report.json` checks 15 fields, cue/end, reference and checkpoint contract; `scripts/motion_math.py --input motion.json --output result.json` checks 2D endpoints, interpolation, pivots, fixed parts, sequence and signs (see `scripts/README.md`). They check structure/arithmetic only, not truth or rendered quality; without execution apply rules manually and do not claim they ran.
