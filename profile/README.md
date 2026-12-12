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
  <a href="https://pkg.ferron-lang.dev/@ferrebar/ui">Ferrebar UI</a>
</p>

[![A music player built with Ferrebar UI, with dockable panels and live theme controls](https://ferron-lang.dev/ferrebar-studio.png)](https://pkg.ferron-lang.dev/@ferrebar/ui)

## Start with a window

Use Ferron and Anvil 0.11.0-alpha.5 or newer. In an existing project, add the packages you import.

```sh
anvil add ferrebar/ui
anvil add ferrebar/ui-kit
anvil add ferrebar/desktop
```

Anvil downloads packages from [pkg.ferron-lang.dev](https://pkg.ferron-lang.dev/@ferrebar) and records versions and checksums in `anvil.lock`. The import for `ui-kit` is `ui_kit`.

Start with the [counter](https://github.com/ferrebar/desktop/blob/main/examples/counter/src/main.fer) and the [Linux build requirements](https://github.com/ferrebar/desktop#try-it).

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

For low-level access, [GLFW](https://pkg.ferron-lang.dev/@ferron-lang/glfw) and [Vulkan](https://pkg.ferron-lang.dev/@ferron-lang/vulkan) are available directly from Ferron.

## Examples

- [Counter](https://github.com/ferrebar/desktop/tree/main/examples/counter) shows how to open a window and update the model when a button is clicked.
- [Mixer](https://github.com/ferrebar/desktop/tree/main/examples/mixer) connects a [volume control](https://pkg.ferron-lang.dev/@ferrebar/mixer) to audio playback.
- [UI Showcase](https://github.com/ferrebar/studio) demonstrates dockable panels, live theme editing and code previews. Try the [demo](https://pkg.ferron-lang.dev/@ferrebar/studio) or explore its [panel components](https://pkg.ferron-lang.dev/@ferrebar/studio-panels).

To measure layout, text shaping and rendering time, run the [UI benchmarks](https://pkg.ferron-lang.dev/@ferrebar/ui-bench).
