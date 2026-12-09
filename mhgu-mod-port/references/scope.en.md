# Agreeing on scope and fidelity

[中文版](scope.md) · [Skill guide](../SKILL.en.md)

Start with a short local inventory of the request, GU features available for reuse and behavior already implemented in the mod. Carry forward the user's plan, base build and audiovisual choices. Ask only about decisions that would change implementation, acceptance or delivery. For a whole weapon, group open questions by topic and let the user answer by item number. When asked to package the existing candidate, use the specified version, payload and description.

## Agreed audiovisual scope

- Port sounds and effects belonging to the weapon or hunter's moves, including startup, swings, charging, counter confirmation, release, follow-ups and recovery. Keep GU's map ambience, wind, rain, ordinary wading and surface footsteps, and background particles. Identify who triggers a layer and which action or contact owns it. Harvest Moon remains on the ground and a Firing Pin attaches to a monster, but both belong to the hunter's skill.
- Carry forward the target variant's exceptions. The Rise-style Long Sword uses GU sounds for ordinary blade contact and deflection, and GU hunter voices. Follow the existing decision on added effects for ordinary draws and sheathing. Test the Iai Spirit Slash counter cue and Silkbind Sakura Slash's detached follow-up sounds under their own conditions. Investigate common Wiredash and weapon-specific Silkbind moves separately and register any exclusive layers. New projects set their own rules for ordinary hits and voices.
- If the user asks to do sound first and defer effects, schedule sound work for this stage. Keep accepted layers, deferred work and suggestions in the handoff under their recorded status. Use the current request to determine what to implement now.

Record the requested edition: standard effects, full effects, or both. Confirm the available runtime and the layers expected in each. [Compare the two editions](audio-and-effects.en.md#building-the-standard-effects-and-full-effects-editions)

## Resolve the remaining choices

| Topic | Questions to resolve |
| --- | --- |
| Source, base and reference | Which game, expansion, platform, patch and local data? Which mod and variant? Which weapon, form or source recording sets the visual and sound reference? |
| Moves and mechanics | Which standard moves, Switch Skills, shared actions or skills are in scope? Does the port include presentation alone or also input, transitions, movement, resource use and success conditions? Which parts keep GU behavior? |
| Sound | Separate action sounds, counter confirmation and skill layers. Which shared originals, random variants, layers, loops or tails are still unaccounted for? Describe audible differences when choosing substitute sounds. Test how each loop stops on interruption. |
| Visuals | Which main flash, flame column, thread, trail or hit attachment makes the move recognizable? Which timing, position and shape must match the source? Decide separately about refraction, secondary ribbons, fine particles, individual casing models, their tumble and their landing trails. Describe the visible difference in-game. |
| Variants and exceptions | Do element, phial type, equipment, scroll or direction change a move's own layers? List the differences for variants actually used. Ground surfaces can serve as test conditions for explosion placement or visibility of a ground skill. |
| Testing and delivery | Which platform, runtime and variant? Which inputs and positive/negative cases must pass? What does existing footage cover? What evidence and local installation package are needed? Enter goals the user has already specified directly. |

Give each item a stable ID. Record the move/layer, source behavior, GU or current mod behavior, user choice and exceptions, and test scene. Fidelity options include the primary source layer, the primary layer plus named details, or a layer-by-layer match. Also allow keeping GU, keeping the current implementation, omitting a layer or deferring the decision until it has been traced. Split motion, sound and visuals when they can be chosen independently. Name the primary layer precisely, for example the main flame and sound of each phial explosion. Record whether reconstruction with GU assets is acceptable and whether the sound is confirmed. Reuse these IDs in the test table to spot omissions at delivery.

**Examples of settled and open items**

> A1. Ordinary deflection. The project uses GU's spark and metallic sound. Record them as retained and trigger a real bounce to check for doubled feedback.
>
> A2. Casing ejection. Is the overall ejection cue enough? The casing model, its tumble and its landing trail can be selected separately.
>
> A3. Water phial. In the original, the blast briefly distorts the scene behind it. That refraction forms the main visible effect. Should the port reproduce it or keep the current water column?

Adapt these questions to decisions that are genuinely open. Compare any source clip the user has already supplied. If the user requested just the primary layer and you discover that refraction creates it, explain what they would see with and without it and ask about that choice before implementing the detail. Record the answer and exceptions in the target project's existing list. Continue the settled work and apply later corrections to both implementation and acceptance criteria.
