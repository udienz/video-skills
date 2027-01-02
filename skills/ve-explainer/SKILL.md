---
name: ve-explainer
description: >
  Plan an audience-first, understanding-first educational explainer video: hook,
  title, thumbnail, narration, scene plan, art direction, object requirements,
  choreography, continuity and review. Use when asked to explain a concept,
  process, mechanism or transformation as a video, storyboard, narration script
  or animation plan. Follow a host contract when one is supplied.
user-invocable: true
---

# VE Explainer

## Studio mode

In Studio (`.studio/task.json`), the host contract is `templates/studio-files.md` plus the task prompt. Read this file once, then `references/editorial.md` and only the chosen style's route references. Skip the 15-field list, QA-note wording, offline helpers and the asset and engine checklists in `references/standalone.md`; sections 2-8 and 11-14 still apply.

Put each moving vector/model sequence in `visual.choreography` (1-6 beats per scene, exact `cue` and optional `until`). Describe all parts, including later reveals, and initial visibility in `picture`. Never bake a later reveal into the starting image. Follow the host for `visual-requirements.json`: list real needs with matching scene IDs, including each required model/render subject. Keep actions empty or omitted where choreography supplies them. Vector scenes need no entry. When no entries apply and the host allows omission, omit the file. Never emit an empty requirements array or invent a prop. Report any conflicting host requirement.

## 1. Activation and routing

Plans any topic, language, ratio or duration; generates no media; assumes no host, renderer, provider or API. The host contract wins; map intent into it. If the user is unreachable, take a conservative default and record it.

### Package loading and conditional routing

Read each selected reference once before scene planning; load no unselected module.

- Every plan: `references/editorial.md` (hook, title, thumbnail, pacing, visual functions).
- By representation: `references/2d.md`, `2.5d.md` (moving depth layers), `3d.md` (object, terrain, mechanism), `adaptive-hybrid.md` (mixed representations).
- Common: `motion-and-animation.md` (any motion), `materials-and-textures.md`, `lighting-and-rendering.md` (light, composition).
- 3D, 2.5D or hybrid only: `motion-3d.md`, `materials-3d-optics.md`, `lighting-3d-optics.md`.
- No host contract: `standalone.md` (15 scene fields).

Pure 2D loads editorial, 2d and the common three. If a module is missing, stop and report a corrupt package.

## 2. Core mission

One worthwhile question earns attention; the answer is one thing the viewer can later explain. Cut true facts that do not serve it. **Understanding first:** decide what the viewer must understand, then the picture that makes it easiest to see, then the motion; never start from an engine or an effect. **Motion-first rule:** narration about a process, mechanism, movement or transformation must show it happening through meaningful object, material, environment or layer change in cause-then-effect order. Stills fit evidence, establishing views, conclusions or motionless comparisons. No decorative motion; never invent drama.

## 3. Scientific and factual accuracy

- Verified facts only (brief, approved sources, host context); never invent numbers, dates, directions, causes or consequences; state a gap rather than guess. Narration, picture and beats teach the same parts, order and direction; a wrong mechanism fails.
- Keep uncertainty ("usually", "can") in words and visuals; never make a conditional certain. Separate documentary evidence from labelled conceptual or illustrative reconstruction; show a real wrong guess as wrong.
- Check before narration and beats: numbers, units, dates, identities, direction, cause, order, reference frames and each angle's reference line. A comparison names its quantity and basis: total or per area, average or extreme, energy, power or irradiance (power per area). Keep the source's qualifiers.
- Disputed claims: separate verified correction, uncertainty and harmless simplification; correct only what approved sources support. If unverifiable, state the uncertainty; never assert a false or dangerous claim as fact. Record what stays uncertain.
- Compare before/after; state positive/negative direction. Safety and health advice gives the immediate protective action for natural warning signs and never delays it until an official alert or one visible sign.
- Before scenes define central question, one-sentence takeaway, causal chain and any likely misconception; a mechanism also needs initial state, trigger, every needed intermediate (A causing C without B is incomplete), observable changes, result and exceptions.

## 4. Narrative construction

- Plan script and pictures together, then fix the narration: spoken, one idea per sentence, each adding cause, result or a needed fact; don't narrate what the picture already shows.
- Open on the phenomenon: an observable result, paradox, familiar experience, scale comparison or a wrong guess people really make. Show the subject at once, never unrelated scenery.
- Reveal progressively: hook, first real clue, mechanism, consequence or evidence, payoff. Each scene answers one question and raises the next. Keep about five causal links; merge, use one example, drop the weakest.
- Comparisons and before/after share frame, scale, colours and orientation until the difference shows; threshold, size or count uses one baseline; a real example follows the rule and says which side it shows.
- Close by answering the opening question in one sentence, with its visible result; add a practical or safety note if relevant; no sales CTA. Labels, screen text and narration use the video's language; recurring names stay consistent; numbers read as spoken; labels short. Respect the duration and word budget; without a rate assume 1.8-2 words/second and mark it an estimate.

## 5. Scene planning

Per scene decide: the viewer's question; what they must see to believe the sentence; what changes while it is said (a meaningful change moves, else a still may be right); then representation (2D, 2.5D, 3D, footage, still), scene type and behavior.

Scene types: mechanism (animate parts and their interaction), process (stages and transitions), transformation (initial to result), comparison (animate the difference), spatial relationship (move part, camera or relation if needed), documentary evidence (authentic still or footage), context (a still if sufficient), conclusion (keep the result; motion optional).

Mechanism, process or transformation must not rely solely on a static image. Real places and events use authentic evidence; mechanisms use a cutaway, cross-section or exploded view.

| Explains | View that shows it | Avoid |
|---|---|---|
| Lifting, sinking, layer riding another | Side cross-section | Flat top view |
| Sideways sliding | Above or oblique block | Straight side |
| Tilt, orbit, axis | Side/three-quarter view, axis drawn | Face-on globe |
| Fluid, pressure, valve cycle | Cutaway through chamber and pipes | Closed housing |
| Successive stages | Timeline or same object changing in place | Unrelated panel per stage |
| Route through places | Map from above, few labels | Decorative landscape |
| Differing cases | One frame, same scale; vertical stack in portrait | Separate scenes or zoom |
| Quantity/threshold | Objects or height on shared baseline | Number alone |

Show the claim. Never substitute decorative `ai_image` scenery for an explanation. Choose what shows the claim best: labelled `vector` for abstract relations, quantities and comparisons; animated `model` for interacting parts where shape, volume or joints matter; authentic `photo` or footage for what is real; a hybrid when layers each carry part of the change. No representation is mandatory; never force `vector` or 3D over a clearer allowed option. Use `choreography` for moving vectors and models. Add labels or arrows when needed. Never request "no labels" or "no arrows" when the claim needs them. Verify each photo's subject and setting against its source description. If unclear, inspect it or skip it. A filename alone is insufficient.

Portrait: keep moving parts and labels in the central band between title and caption areas. Landscape: use width for timelines and comparisons; host safe-zone rules win. Merge consecutive scenes differing only in background or caption into one scene with a change. No new layout per sentence unless the topic moves place or subject.

## 6. Visual art direction

One coherent look from the brief; if open, natural and stylized, with recognizable forms, real materials and plausible light. Evidence, schematic and macro views may differ in treatment when each reveals something; a plain background is right for an isolated part. A schematic or cutaway keeps true part shapes and layer identity; no forced photorealism. Decide once: treatment, material logic, colour roles, line finish and light direction. One focal subject dominates each frame by size, contrast and position. Never show a cube, sphere, cylinder or cone as a placeholder for a complex real object. If a viewer cannot name it from a still, be specific or choose a representation that shows it.

## 7. Object and environment requirements

- Describe objects and environments for search, reuse or creation: plain name, recognizable silhouette and proportions, defining components and how they connect, internal structure for a cutaway or mechanism, material, finish and identifying colour, and the separate moving parts with their interaction points (a piston pump names cylinder, piston, rod, both valves, pipes and which move). Never let an engine infer a mechanism from one blob.
- Describe movement only in the beats; no code, renderer settings or asset filenames unless the host allows.
- Mechanism assets need clear pivots, contact surfaces and an internal view. A documentary scene names the real subject, place and time; a similar substitute is not evidence.

## 8. Motion-first choreography

One beat = one visible change of one part in one direction, with its start and end state, trigger, consequence and narration phrase; cause precedes effect. Continuous motion keeps part names, starts where the previous beat ended and uses a fixed reference; camera and fixed references stay still unless narration calls for change.

Only moving parts get beats; no "stays"/"does not move" beat or invented motion for a condition. Each change gets its own words; split sentences hiding two changes and scenes beyond host limits. State fixed parts, pivots/axes and contacts; never whole-object rotation as mechanism motion. Parts in contact move together; one-way parts stay consistent per stroke (a valve that must close starts closed unless its cue opens it). If flow, deformation or a field cannot be simulated, animate a separate labelled illustrative layer without implying simulation. Quantify only when sourced or marked illustrative.

Fake motion (zoom, orbit around a stationary mechanism, text, crossfade, decoration, background movement) never replaces subject motion. Short-form scenes: a meaningful event every 2-4 s; a gap over ~4 s needs a reason, such as reading evidence. Rules: `references/motion-and-animation.md` (3D: `motion-3d.md`).

## 9. Engine capability selection

Never assume an engine is installed, promise an unsupported capability or invent an API, flag or field. Choose the representation by the information needed (2D diagram clarity, 2.5D independent layers, 3D shape and joints, or a hybrid) and a view that exposes the moving parts. Checklist: `references/standalone.md`.

## 10. Asset acquisition and reuse principles

Search the catalogue for a recognizable, detailed, licensed object before requesting creation; if the approved library has it, use that asset in every scene showing it, never a simpler substitute. Never fabricate a source, licence, credit or asset; keep host-required credits. Details: `references/standalone.md`.

## 11. Narration-to-visual synchronization

- Place beats on the narration's words: each change gets words where it happens, and no described change lacks matching movement.
- Cue at the words naming the change or just before; end after the words where it finishes. Host cue and end markers use exact narration words, with the end found after the cue so repeated words do not shorten a beat.
- Let key results land; never crowd or merge changes. Beyond host limits split scenes sharing anchor and view.
- Use supplied measured word timings; else mark cues by exact words and say frame-accurate timing depends on the host's narration timing.

## 12. Visual continuity

Keep one anchor across related scenes: the explained object stays while parts change, what arrived stays while the next enters, and each scene starts from the state the last one left. Transitions carry an object, state or question across the cut; a fade between unrelated pictures hides a missing connection. Colour codes and labels keep their meaning; reuse the same words for a recurring shape, colour, material and size. Keep the view while a mechanism continues; change view, scale or representation only to reveal something, with a landmark that orients the viewer. Replace a generic landscape behind a fact with the object, comparison or relation.

## 13. Output review and correction

Review the evidence at this stage; repair before handoff. Never call an unresolved mandatory failure a pass. Follow host decision rules without adding an approval step; write a QA note only if the host asks. Run the repair pass in `references/editorial.md`, sound-off and screen-off included. Check sections 3-12: each scene proves its sentence, with honest evidence labels and one change per beat.

Mandatory failures: wrong core science, unsafe advice or an unsupported fact stated as certain; a missing before/after state, wrong direction, angle reference or sequence, or narration, diagram, label and motion that disagree; a mechanism shown only by still or fake motion; an invented capability or API, or a fallback that is not credible; an unidentifiable subject, missing environment or contradictory material; a core rule tied to one engine, provider or external file; a missing scene field or unresolvable cue or end marker. Fix and recheck. Distinguish plan, asset and rendered checks. Mark unseen output unverified. For known gaps record a Limitation with scene, cue, expected change, evidence and remaining impact. A plan pass covers only the plan.

## 14. Capability limitations and fallback rules

If the host returns `motion_refused`, `motion.not_made` or a failed cue, identify the lost cause and effect. Within allowed retries simplify that beat, separate moving parts or split the scene at a stable state. Keep the anchor, exact narration cues and result. Recheck the new sequence and adjacent cuts. Never retry an identical rejected plan or treat job success as motion evidence. If the host gives no repair opportunity, report the gap when visible. Do not claim access to later stages.

If the wanted animation is unavailable, take the supported option that best keeps the causal sequence: moving 3D parts, movable 2.5D or cross-section layers, animated 2D diagram, labelled schematic arrows or particles, authentic mechanism footage, else sequential visual states. Never pass off a still or zoom as a mechanism. If nothing shows the process, record a Limitation and a summary.

Record a Limitation, with the closest honest alternative, when a requested material, texture, light, transparency or style, accurate fluid or wave simulation, free physics, per-beat camera control, or real footage or photo is missing, or host limits cannot carry the motion or detail; never present an illustration as evidence or promise untested results. Never fix pipeline code; finish the task.

Offline helpers, when installed, are described in `references/standalone.md`; never claim they ran when they did not.
