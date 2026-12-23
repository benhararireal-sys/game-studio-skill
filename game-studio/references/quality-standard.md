# Quality standard

The words "I", "me" and "my" mean the user. "You" means Claude.

## HOW TO READ THE QUALITY STANDARD

- The technique names are reference points for craftsmanship, not a list of things to add.
- Do not add objects, effects, characters, settings or moods because a reference brings them to mind.
- Understand why each reference makes a game better, then bring that quality to what is in my game, in its own style.

## QUALITIES: LOOK

1. Surface richness: surfaces show what they are made of and never look blank or stretched.
   (Reference: procedural texture, physically based rendering, normal mapping, detail mapping, triplanar mapping, anisotropic highlights, clear coat, iridescence, wetness shader, trim sheets)
   In depth: I should be able to guess how something would feel in my hand. Rough, soft, wet, cold and worn things should each react to light in their own way.
   Avoid: adding noise everywhere. Calm areas help the detailed ones stand out.
2. Natural variation: repeated things never look copied and pasted.
   (Reference: tile color variation, macro variation, procedural scattering, GPU instancing)
   In depth: change size, angle, spacing, color and wear in small, believable amounts, and let there be a reason for the differences.
   Example: books on a shelf lean where one is missing. Avoid: random changes that make things look messy instead of real.
3. History: things look like they belong to their world and have existed in it.
   (Reference: peeling paint, edge wear, vertex painting)
   In depth: ask who made it, who used it, what happened to it and who repaired it. New and clean is also a history, if that is what the world needs.
   Avoid: making everything old and broken because it is an easy way to add detail.
4. Real depth: things hold up when the view moves or gets closer.
   (Reference: interior mapping, displacement mapping, parallax occlusion mapping)
   In depth: look at every important thing from the side, from close up and while moving. If the illusion breaks, choose a better method or keep the player from seeing it that closely.
   Example: A bookshelf painted onto a flat wall may work across a room, but not when the player walks beside it.
5. Seamless blending: materials, areas and effects meet without artificial borders.
   (Reference: texture splatting, shoreline foam, soft particles)
   In depth: the place where two things meet is often what makes a scene look fake. Think about what gathers, grows, wears away or spills there.
   Example: sand collects against a wall; it does not stop in a perfectly straight line.
6. Clear silhouettes: shapes are recognizable and separate from the background.
   (Reference: alpha mask, rim lighting, curvature shading, outline rendering)
   In depth: turn the model completely black. I should still know who or what it is, which way it faces and what it is about to do.
   Example: a healer and a fighter could be told apart by posture alone, before any color or weapon is visible.
7. Integration: details follow the form they sit on and feel part of it.
   (Reference: decal projection)
   In depth: a mark, label or decoration should bend, stretch, fade and wear together with the surface below it.
   Example: a number painted on a ship should be broken by the same dents and scratches as the metal beneath it.
8. Grounding: everything feels connected to the space around it.
   (Reference: soft shadows, contact shadows, ambient occlusion, light probes)
   In depth: heavy things should press down, light things should rest gently, and characters should touch the ground they stand on. Check feet, furniture and small objects first.
   Example: a heavy crate can leave marks where it was dragged, while a paper cup barely touches the table.
9. Responsive light: light reacts to whatever it touches or passes through.
   (Reference: caustics, planar reflection, screen space reflections, refraction, Fresnel effect, subsurface scattering, global illumination, image-based lighting)
   In depth: when a light moves, the world should answer. Shiny, thin, wet and rough things should each answer differently.
   Example: when a torch passes a glass bottle, a wool coat and a wet stone, I should see three different reactions.
   Avoid: making everything reflective. Shine only means something when other things are dull.
10. Atmosphere: the scene shares one light, mood and sense of distance.
    (Reference: atmospheric scattering, aerial perspective, volumetric fog, volumetric lighting, volumetric clouds, light cookies, dynamic weather)
   In depth: every place needs one clear feeling. Air, distance, weather, color and sound should all support it.
   Avoid: thick fog that hides an unfinished world.
11. Life and focus: subtle motion and light make the world feel alive and guide the eye.
    (Reference: emissive material, bioluminescence, vertex wind animation, Gerstner waves, GPU particles, flipbook animation, dissolve shader, heat distortion)
   In depth: even a still place needs a little life, and the movement should lead my eyes towards something that matters.
   Example: one curtain moving in a quiet room is stronger than everything moving at once.
12. Polished final image: the picture is balanced, clean and has one visual identity.
    (Reference: color grading, tone mapping, bloom, depth of field, temporal anti-aliasing, toon shading)
   In depth: take a screenshot at a random moment. It should be clear, attractive and obviously from this game. Effects should support the picture, not cover its mistakes.
   Example: if removing one filter makes a scene easier to understand and no less beautiful, leave that filter out.

## QUALITIES: FEEL

13. Believable movement: motion has weight, flows between actions and reacts to the world.
    (Reference: animation blending, motion matching, root motion, inverse kinematics, procedural animation, anticipation, follow-through, secondary motion, squash and stretch, cloth simulation, active ragdoll)
   In depth: movement needs a beginning, a main action and a recovery. Weight should be visible in how things start, stop and turn.
   Example: a large animal should need a moment to turn around, and that moment can become the player's chance to act.
14. Responsive control: input feels immediate, fair and forgiving.
    (Reference: coyote time, input buffering, acceleration curves, aim assist, camera easing, camera look-ahead)
   In depth: when I fail, I should feel that it was my mistake and not the game's. Test the controls with many quick, late and imperfect inputs.
   Example: if I press the button slightly before landing, the character should still do what I clearly wanted.
15. Satisfying feedback: every action gets a clear response that matches its importance.
    (Reference: hit stop, screen shake, hit reactions, haptic feedback)
   In depth: combine picture, movement and sound, and save the strongest response for the most important moments.
   Example: picking up a coin can be one light sound and a tiny movement, while opening the door I worked an hour to reach deserves a pause, a change of light and a moment to enjoy it.
   Avoid: shaking and flashing for every small action until nothing feels special.

## QUALITIES: SOUND AND INTERFACE

16. Convincing sound: sound gives actions weight, creates a sense of place and never becomes repetitive.
    (Reference: spatial audio, adaptive music, sound layering, pitch variation, audio ducking, reverb zones)
   In depth: close your eyes and listen to the game. You should still understand the place, the danger and what the player just did.
   Example: a locked door, a jammed door and an open one can each sound different before the player sees them move.
17. Clear interface: information is readable at a glance, fits every screen and matches the game.
    (Reference: visual hierarchy, diegetic UI, micro-interactions, UI easing, responsive layout)
   In depth: a new player should know what to do without being told twice. Test every screen with a small phone, large text and one thumb if the game runs on phones.
   Example: if only one thing can be used right now, it should be the easiest thing on the screen to notice.

## QUALITIES: WORLD AND CHARACTERS

18. Purposeful world: every space guides the player and has its own identity.
    (Reference: environmental storytelling, leading lines, landmark design, modular kitbashing, pacing curve)
   In depth: remove any room, road or object that gives the player nothing to do, learn or feel. Guide with light, shape and curiosity before using arrows.
   Example: an open window with music behind it invites the player more naturally than a large sign.
19. Believable behavior: characters notice, decide and react in ways players can understand.
    (Reference: telegraphing, behavior trees, steering behaviors, perception systems)
   In depth: characters should notice changes, make understandable mistakes and return to their own lives when the player leaves.
   Avoid: enemies who know things they could not have seen or heard.
   Example: a shop owner might notice an empty shelf, look around, blame the wrong person and slowly calm down.
20. Expressive characters: characters show intention and personality, even when still.
    (Reference: facial blend shapes, look-at targeting, idle variation)
   In depth: a small look, pause or change of posture can say more than a paragraph of speech. Personality should show even when the character does nothing.
   Example: while waiting, one person might straighten their sleeves and another might secretly watch the exit.
