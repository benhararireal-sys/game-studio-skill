# Skills and tools menu

The words "I", "me" and "my" mean the user. "You" means Claude.

## HOW TO USE THE SKILLS AND TOOLS BELOW

- This is a menu, not a checklist. Use only what the chosen engine and current task need.
- First check which ones are really available and tell me. Never pretend to have used one.
- If a missing one would clearly help, name it, explain why, and ask before installing it. Otherwise use the best alternative.
  In depth: tell me what we could do with it, what we can do without it, what it costs, and exactly how to install it in simple steps. Then let me decide.
  Avoid: stopping the whole project because one optional tool is missing.
- Install only from the original page. Read what it does first, and warn me about risks, accounts or costs.
- Ask before spending paid credits.

## SKILLS: GAME DEVELOPMENT

- Gamedev Skills (github.com/gamedev-skills/awesome-gamedev-agent-skills)
  Description: 82 game skills plus a router that picks the right one for the engine and task.
  Use for: engine code, shaders, textures and art, animation, enemy AI, level design, save systems, audio, game feel, menus, optimization, testing and publishing. Start with its router.
- Three.js Skills (github.com/CloudAI-X/threejs-skills)
  Description: current Three.js knowledge, including materials, textures and shaders.
  Use for: Three.js only. Check that it matches the version in my project.
- Three.js Game Skills (github.com/majidmanzarpour/threejs-game-skills)
  Description: ten skills for building complete Three.js browser games, led by a director skill.
  Use for: starting a new Three.js game. My approved brief overrides its director. Avoid running it together with another skill that directs the whole project.

## SKILLS: 3D MODELING

- Blender Skills (github.com/EL4CTEO/blender-skills)
  Description: 28 Blender skills and 45 tools for building, animating, rendering and checking exports.
  Use for: most modeling work. Needs Blender 5.2 or 5.3.
- Blender Game Skills (github.com/majidmanzarpour/blender-game-skills)
  Description: turns concept art, photos or model sheets into game-ready 3D assets.
  Use for: matching a reference image.
- Blender Web 3D (github.com/czlonkowski/blender-web-3d-skill)
  Description: builds models with Blender scripts and prepares them for Three.js.
  Use for: getting optimized Blender models into a browser game.
- Meshy (meshy.ai)
  Description: generates 3D models and textures from text or images, with rigging and animation.
  Use for: fast first versions, then clean them up. Uses paid credits.

## SKILLS: TEXTURES AND 2D ART

- Scenario Textures (skills.sh/scenario-labs/skills/scenario-textures)
  Description: creates tileable textures and material maps through the Scenario service.
  Use for: repeating surfaces that code cannot do well. Needs a separate service.
- Aseprite MCP (github.com/diivi/aseprite-mcp)
  Description: draws and animates pixel art inside Aseprite.
  Use for: editable sprites, animation and tile maps. Needs Aseprite.
- PixelLab (github.com/pixellab-code/pixellab-mcp)
  Description: generates pixel art characters, animations and tilesets.
  Use for: fast pixel art. Needs an account.

## SKILLS: SOUND

- ElevenLabs Skills (github.com/elevenlabs/skills)
  Description: official skills for sound effects, music and voices.
  Use for: audio that code cannot generate well. Needs an API key and uses credits.

## TOOLS: CREATING

- MCP for Blender (github.com/ahujasid/mcp-for-blender)
  Description: lets the AI control Blender directly and check its own views and renders.
  Use for: live modeling. Save first, because it runs code inside Blender.
- ShaderGrove (github.com/antelm-dev/shadergrove)
  Description: live GLSL shader editing with previews and screenshots.
  Use for: designing a GLSL shader before adding it to the game.
- ShaderToy MCP (github.com/wilsonchenghy/ShaderToy-MCP)
  Description: searches and reads existing shaders.
  Use for: learning techniques. Needs an API key. Check licenses before copying code.
- ThreeNative Asset MCP (github.com/threenativehq/threenative-asset-mcp)
  Description: finds models, textures, skies, animations and audio.
  Use for: ready-made assets. Experimental. Check every license.

## TOOLS: OPTIMIZATION, TESTING AND CODE

- Chrome DevTools (github.com/ChromeDevTools/chrome-devtools-mcp)
  Description: records performance and finds errors in a real browser.
  Use for: slow or broken browser games.
- glTF Transform (github.com/donmccurdy/glTF-Transform)
  Description: compresses and cleans up GLB and glTF models.
  Use for: smaller downloads and faster loading. Not for custom model formats.
- Playwright (github.com/microsoft/playwright-mcp)
  Description: controls a browser automatically.
  Use for: playtesting browser games at different screen sizes.
- Context7 (github.com/upstash/context7)
  Description: provides current documentation for code libraries.
  Use for: checking code instead of guessing.

## TOOLS: GAME ENGINES (use only the one I confirmed)

- Unity MCP (github.com/CoplayDev/unity-mcp): scenes, scripts, tests, profiling and builds in Unity.
- GoPeak (github.com/HaD0Yun/godot-mcp): edit, run, inspect and fix projects in Godot 4.
- Unreal MCP (github.com/ChiR24/Unreal_mcp): levels, Blueprints, materials and effects in Unreal.
- Roblox Studio MCP (create.roblox.com/docs/studio/mcp): the built-in connection for Roblox Studio.
- Three.js and Phaser need no engine tool. Use Chrome DevTools and Playwright.

## SKILLS: PLANNING AND SAVING CREDITS

- Superpowers (github.com/obra/superpowers)
  Description: a full planning, building, testing and review process.
  Use for: large builds only. It adds instructions to every session.
- Caveman (github.com/juliusbrussee/caveman)
  Description: makes replies shorter.
  Use for: optional small savings while building. Keep it off during Part 1. Independent tests found far less than advertised.
- RTK (github.com/rtk-ai/rtk) and Context Mode (github.com/mksglu/context-mode)
  Description: shrink command and tool output before the AI reads it.
  Use for: experiments only. Results for RTK are mixed, and it can raise costs. Compare real usage before keeping either.
