<p align="center">
  <img src="https://raw.githubusercontent.com/ferrebar/.github/main/profile/ferrebar-logo.png" alt="Ferrebar logo" width="200">
</p>

<h1 align="center">Ferrebar</h1>

<p align="center">
  <b>The rebar your game is cast around.</b><br>
  A framework, not an engine, for building games and engines in
  <a href="https://github.com/ferron-lang">Ferron</a>.
</p>

---

Ferrebar is to Ferron what [BRUTAL](https://github.com/ahwootech/BRUTAL) is
to C#: a small set of libraries a game stands on, and nothing it has to
live inside. Your game owns its loop, its threads and its data. Pick a renderer or
record Vulkan commands directly. The same UI components can also run in
a desktop window.

## Principles

- **A framework, not an engine.** Ferrebar gives you the steel; the shape
  of the building is yours. Each game decides where precision matters, how
  it simulates, and how it draws.
- **C at C cost.** Bindings are generated from C headers with
  `anvil ffi gen`, and every C layout is checked against clang's at
  compile time. Vulkan, physics, fonts, and audio are one `extern "C"`
  call away.
- **No collector to fight.** Ferron frees memory deterministically, with
  no tracing GC. GPU objects are affine resources: each closes exactly
  once, in order, and a leak shows up as a live handle.
- **Threads without data races.** Windowing on `main`, a pinned render
  actor, a simulation actor at its own rate, and mapped GPU memory split
  into disjoint parts that workers fill in parallel.
- **Take what you need.** One package per library, each with its own
  repository and version, so a game pulls in only what it uses.
- **Built by shipping.** A library joins Ferrebar when a real game needs
  it, not before.

## Packages

| Area | Package | Over | Status |
|---|---|---|---|
| Windowing and input | [`ferron-lang/glfw`](https://github.com/ferron-lang) | GLFW 3 | in Ferron's org |
| Graphics | [`ferron-lang/vulkan`](https://github.com/ferron-lang) | Vulkan 1.4 | in Ferron's org |
| Graphics | `vkx` | device setup, frames, resize and synchronization | tested locally |
| Graphics | `vma`, `shaderc` | VMA, shaderc | planned |
| UI | `ui` | keyed components, layout, focus, motion and draw lists | tested locally |
| UI | `ui_vk` | Vulkan painter, GLSL materials and isolated layers | tested locally |
| UI | `ui_glfw`, `desktop` | GLFW input, Linux application windows, IME and accessibility | tested locally |
| Text | `ui_text` | FreeType, HarfBuzz, FriBidi and Fontconfig | tested locally |
| UI examples | `mixer`, `ui_bench` | shared volume panel and release frame measurements | tested locally |
| Text | [`freetype`](https://github.com/ferrebar/freetype) | FreeType 2 | **v0.1.0** |
| Assets | `gltf`, `ktx` | glTF 2.0 in pure Ferron, libktx | planned |
| Physics | `physics2d`, `physics3d` | Box2D 3.2 and Jolt 5.7 | tested locally |
| Audio | `audio` | OpenAL Soft, libsndfile, spatial effects and music streaming | tested locally |
| Diagnostics | `renderdoc`, `tracy` | RenderDoc, Tracy | planned |

Plain bindings that any Ferron program can use live in
[ferron-lang](https://github.com/ferron-lang); Ferrebar holds what a game
needs on top of them.

## Status

Ferron is self-hosted and in alpha. The local Chimes sample runs both
physics engines and turns contacts into spatial sounds. The Relay and
Gull Point templates can opt into either library independently.

---

<sub>Ferrebar shares no code with BRUTAL. BRUTAL is © Ahwoo Limited under
the BRUTAL License v1.0.</sub>
