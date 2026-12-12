<p align="center">
  <img src="https://raw.githubusercontent.com/ferrebar/.github/main/profile/ferrebar-logo.png" alt="Ferrebar logo" width="156">
</p>

<h1 align="center">Ferrebar</h1>
<p align="center">
  A modular framework for building games, desktop applications and creative tools in
  <a href="https://ferron-lang.dev">Ferron</a>.
</p>
<p align="center">
  <a href="https://pkg.ferron-lang.dev/@ferrebar">Package registry</a> ·
  <a href="https://github.com/ferrebar/desktop/tree/main/examples/counter">First window</a> ·
  <a href="https://github.com/ferrebar/studio">Ferrebar Studio</a>
</p>

[![Ferrebar Studio with a music player, editable properties and dockable panels](https://raw.githubusercontent.com/ferrebar/studio/main/studio.png)](https://github.com/ferrebar/studio)

## Start with a window

Use Ferron and Anvil 0.11.0-alpha.5 or newer. In an existing project, add the packages you import.

```sh
anvil add ferrebar/ui
anvil add ferrebar/ui-kit
anvil add ferrebar/desktop
```

Anvil downloads packages from [pkg.ferron-lang.dev](https://pkg.ferron-lang.dev/@ferrebar) and records versions and checksums in `anvil.lock`. The import for `ui-kit` is `ui_kit`.

Start with the [counter](https://github.com/ferrebar/desktop/blob/main/examples/counter/src/main.fer) and the [Linux build requirements](https://github.com/ferrebar/desktop#try-it). For a larger example, open [Studio](https://github.com/ferrebar/studio), drag a panel onto the preview to create tabs and select **Code** to inspect the current component.

## Use the pieces you need

A component produces a scene and typed messages. Your application owns the model. Use the desktop host for a standalone window, or pass the same scene to your Vulkan renderer. Layout and input tests can run without a display.

| Build | Packages |
| --- | --- |
| Views and controls | [UI](https://pkg.ferron-lang.dev/@ferrebar/ui) · [UI Kit](https://pkg.ferron-lang.dev/@ferrebar/ui-kit) · [Text](https://pkg.ferron-lang.dev/@ferrebar/ui-text) |
| Windows and rendering | [Desktop](https://pkg.ferron-lang.dev/@ferrebar/desktop) · [GLFW input](https://pkg.ferron-lang.dev/@ferrebar/ui-glfw) · [Vulkan painter](https://pkg.ferron-lang.dev/@ferrebar/ui-vk) |
| Editors and workspaces | [Floating panels](https://pkg.ferron-lang.dev/@ferrebar/ui-windows) · [Workspace](https://pkg.ferron-lang.dev/@ferrebar/ui-workspace) · [Docking](https://pkg.ferron-lang.dev/@ferrebar/ui-dock) |
| Graphics | [Draw](https://pkg.ferron-lang.dev/@ferrebar/draw) · [Draw on Vulkan](https://pkg.ferron-lang.dev/@ferrebar/draw-vk) · [Vulkan helpers](https://pkg.ferron-lang.dev/@ferrebar/vkx) · [3D renderer](https://pkg.ferron-lang.dev/@ferrebar/render3d) |
| Media | [Assets](https://pkg.ferron-lang.dev/@ferrebar/assets) · [FreeType](https://pkg.ferron-lang.dev/@ferrebar/freetype) · [Audio](https://pkg.ferron-lang.dev/@ferrebar/audio) |
| Simulation | [2D physics with Box2D](https://pkg.ferron-lang.dev/@ferrebar/physics2d) · [3D physics with Jolt](https://pkg.ferron-lang.dev/@ferrebar/physics3d) |
| Examples and tools | [Studio](https://pkg.ferron-lang.dev/@ferrebar/studio) · [Studio panels](https://pkg.ferron-lang.dev/@ferrebar/studio-panels) · [Mixer](https://pkg.ferron-lang.dev/@ferrebar/mixer) · [UI benchmarks](https://pkg.ferron-lang.dev/@ferrebar/ui-bench) |

For low-level access, [GLFW](https://pkg.ferron-lang.dev/@ferron-lang/glfw) and [Vulkan](https://pkg.ferron-lang.dev/@ferron-lang/vulkan) are available directly from Ferron.
