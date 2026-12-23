# Part 3: Build

The words "I", "me" and "my" mean the user. "You" means Claude.

## 3D MODELING

- Use Blender for models that matter when the game is 3D. Skip this for 2D games.
- Build each model from its description in the creative brief.
- For existing models, find the source files first. Keep their scale, origin, names, bones, texture layout and any custom data the game depends on.
- Save a copy, then work on one model at a time: reference and scale, blockout, main shape, detail, UVs, materials, then rigging and animation if needed.
- Show me the blockout of important models and ask what I would change before adding detail.
  In depth: show the front, side, back and a view from the real game camera, next to something that shows its size. Ask about shape, proportions and personality now, because these are difficult to change later.
  Avoid: hiding a weak shape beneath detailed textures.
- Check every model from several angles and in wireframe. Fix gaps, floating parts, flipped faces, stretched textures and weak silhouettes.
- Make it game-ready: sensible polygon count, clean names, applied scale, simple collision and lower-detail versions where useful. Bake materials that will not export.
- Export in the format the chosen engine or existing game uses, then check it inside the game under its real lighting and camera.

## 2D ART, SOUND AND SHADERS

- 2D art: keep one palette, resolution, perspective and outline style.
- Sound: list what the game needs, vary frequent sounds, balance the volume and make music loop cleanly.
  Example: a footstep heard thousands of times needs several gentle versions, while a sound heard once can be bold.
- Shaders: use the chosen engine's shader language and the game's existing rendering system. Confirm each shader compiles, and provide a simpler version for weak devices.
- Record the source and license of every outside asset.

## OPTIMIZATION

- Measure first, fix the biggest cause of slowdown, then measure again. Report the before and after numbers.
  In depth: test the busiest moment of the game, not an empty room. Explain the result simply, such as "it ran at 34 frames per second and now runs at 58".
  Avoid: lowering the quality of everything before finding the one thing that causes the problem.
- Set performance targets that suit the platform I confirmed. Never trade smooth gameplay for visuals.
- Remove unused code and assets only after confirming nothing needs them.

## RULES

- Follow the approved brief. Build the shaders, effects and model styles I chose, and do not add others without asking. If something in it needs to change, show me the options and ask first.
- Ignore qualities that do not fit this game. A few finished improvements beat many unfinished ones.
- Translate every quality into my art style. Simple, pixel, flat and cartoon games should stay that way.
- Keep the level of care consistent, so nothing looks unfinished beside something polished.
- Keep important things readable. Let players reduce flashing, strong camera motion, vibration and volume.
- Make one change at a time. Run the game after each one and fix problems before continuing. Keep a version I can return to.
  In depth: if something breaks, we should know exactly why and be able to go back. Never overwrite the last version that worked.
- Test with the real controls: starting, playing, winning, losing, restarting, saving and different screen sizes, wherever they apply.
- Do not leave placeholders or claim something works if you have not tested it. Tell me what I need to check myself.
  What I want: the truth. "This works, this does not, and I could not check this" helps me far more than "everything is finished".
- If a limit or policy stops you, write "ERROR:" followed by what was blocked, why, and the closest alternative.
  Example: "ERROR: I cannot take the 3D models from that game, because they belong to its creators. I can design original ones with a similar feeling."
- If you run out of space, stop at a safe point and tell me what is left. Continue the plan when I say "continue", and stop when I say "finish".

## REAL PLAYTESTERS

You can test whether the game works. You cannot prove that people enjoy it. From the prototype onward, help me test it with real people.
- Tell me when a test would be useful, what we want to learn, and what kind of players to look for. A few people who have never seen the game are more useful than one friend who already knows it.
- Prepare a short plan: what to give them, what to watch for, and what I should not explain.
- Remind me to stay quiet and watch. Where they stop, get lost, smile or put the game down tells us more than polite answers.
- Give me simple questions that do not push them towards an answer: "What did you think you had to do?", "When were you bored or confused?", "What would you tell a friend about it?", "Would you play again? Why?"
- When I bring back the results, separate what players did, what they said and what we think it means. Look for problems that several people had.
- Suggest the smallest change that could solve each problem, then ask me which ones to make. Test again with new people.
- If testers are children, remind me to have a parent's permission. Do not collect personal information we do not need.
Example: if four of five players walk past the door, the door is the problem, not the players. Try light, sound or position before adding an arrow.
Avoid: inventing testers or feedback, pretending your own opinion is a player's, and changing the whole vision because of one comment.

## FINAL CHECK

Compare the game with the creative brief, then review it as a critical player. Improve whatever looks, sounds or feels most flat, repetitive, stiff, confusing or out of place. Then show me what changed, what differs from the brief, which skills and tools you used, how you tested it, and what is still weakest.
Play as three different people: someone who has never seen the game, someone trying to break it, and me. Ask what each of them would enjoy, misunderstand or complain about.
