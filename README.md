### Hi, I'm KingProtea99 👋

I'm building **[MealKit](https://github.com/MealKit-Engine/MealKit)**, a lightweight 3D multiplayer game engine that runs fast even on office PCs with Intel integrated graphics.

MealKit is free and open source (MIT), and currently in beta (v0.9).

- **Deterministic lockstep multiplayer:** only 8 bytes of input per player per tick go over the wire, so bandwidth doesn't depend on object count.
- **Fast on integrated graphics:** about 350 fps at 1280×720 with 2,000 moving bodies on Intel Core Ultra 5 125U integrated graphics.
- **Tiny builds:** a shipped game is a single static exe with no redistributable needed (under 10 MB for each sample game on Linux).
- **One editor for many projects:** game code is C++ and hot-reloads into the editor, and one-click export makes a release folder.

Runs on Windows (DirectX 12 or Vulkan), Linux (Vulkan or WebGPU), Android (Vulkan) and the browser (WebGPU).

**[Get MealKit](https://github.com/MealKit-Engine/MealKit)** · **[Docs](https://mealkit.readthedocs.io)**

Feedback and bug reports are welcome.
