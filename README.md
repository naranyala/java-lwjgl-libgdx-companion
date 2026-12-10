# Awesome Java LWJGL + libGDX Companion Utilities

A curated catalog of Java libraries and tools that extend [LWJGL](https://www.lwjgl.org/) and [libGDX](https://libgdx.com/) game development.

Use this repository to discover utilities for a complete game stack: runtime engine, authoring tools, asset pipeline, scripting, profiling, packaging, and multiplayer infrastructure.

> **Perspective:** This catalog covers both projects built directly on LWJGL/libGDX and projects using those technologies as foundations for an in-house engine and editor.

## Contents

- [Core engines](#core-engines)
- [Building an in-house stack](#building-an-in-house-stack)
- [Runtime architecture](#runtime-architecture)
- [Editor architecture](#editor-architecture)
- [Catalog](#catalog)
  - [Math and data](#math-and-data)
  - [Engine systems and runtime](#engine-systems-and-runtime)
  - [Scene and entity systems](#scene-and-entity-systems)
  - [UI and editor tooling](#ui-and-editor-tooling)
  - [Graphics and shaders](#graphics-and-shaders)
  - [Physics and simulation](#physics-and-simulation)
  - [Input and devices](#input-and-devices)
  - [Audio](#audio)
  - [AI and navigation](#ai-and-navigation)
  - [Scripting and automation](#scripting-and-automation)
  - [Networking](#networking)
  - [Assets and serialization](#assets-and-serialization)
  - [Developer workflow and profiling](#developer-workflow-and-profiling)
  - [Platforms and packaging](#platforms-and-packaging)
  - [Testing and debugging](#testing-and-debugging)
- [Choosing the right tool](#choosing-the-right-tool)
- [Starter stacks](#starter-stacks)
- [Adding a utility](#adding-a-utility)

## Core engines

| Project | Engine | Best for |
| --- | --- | --- |
| [LWJGL](https://www.lwjgl.org/) | LWJGL | Low-level access to OpenGL, Vulkan, OpenAL, GLFW, and native platform APIs |
| [libGDX](https://libgdx.com/) | libGDX | Cross-platform Java 2D/3D games with a mature application, graphics, asset, and input API |

## Building an in-house stack

An in-house engine does not need to replace LWJGL or libGDX wholesale. A practical design usually combines native platform and graphics bindings with your own abstractions:

```text
Game and editor applications
  -> Engine API and tools-facing services
  -> ECS, scene graph, resources, scripting, physics, audio, rendering
  -> Platform abstraction
  -> LWJGL 3 / libGDX modules
```

Keep the runtime and authoring layers separate:

| Layer | Own | Adopt | Avoid |
| --- | --- | --- | --- |
| Runtime | Game loop, ECS contracts, module lifecycle, scene format, rendering graph | LWJGL, JOML, physics, ECS, networking | Editor-only UI and JVM reflection in hot paths |
| Tooling | Inspector, history, selection, scene and prefab workflows | ImGui, Scene2D, Swing/JavaFX, asset watcher | Coupling gameplay code to editor panels |
| Assets | Import graph, cache, content identity, hot reload | JglTF, FreeType, serialization libraries | Loading source assets in the shipped runtime |
| Automation | Build tasks, importer rules, validation, packaging | Gradle, JUnit, CI | Hand-maintained platform-specific scripts |

## Runtime architecture

| Concern | First-party implementation | Useful companion | Result |
| --- | --- | --- | --- |
| Frame lifecycle | Fixed, variable, and multi-phase schedulers | LWJGL/libGDX application loops | Predictable update and render timing |
| Objects and composition | ECS or scene graph, component contracts | Artemis-ODB, Ashley | Extensible gameplay data model |
| Rendering | Pass graph, resource lifetime, frame graph | LWJGL/OpenGL/Vulkan, JOML, gdx-gltf | Independent of specific graphics backends |
| Physics | Simulation ownership and transform authority | Jolt JNI, Bullet, Box2D | Shared coordinates and deterministic boundaries |
| Resources | Content registry and asynchronous loading | AssetManager, Jackson, Kryo | Reference tracking and deterministic disposal |
| Input | Action maps and per-frame device state | GLFW, gdx-controllers | Engine-independent gameplay input |
| AI | Scheduler and perception contracts | gdxAI | Reusable behavior trees and navigation |
| Scripting | Script host, reload boundary, API exposure | LuaJ, Kotlin, JavaParser | Designer-facing logic without engine recompilation |
| Distribution | Application manifest and native bundling | Gradle, jpackage, Packr | Repeatable desktop builds |

## Editor architecture

| Editor subsystem | Build around | Companion options |
| --- | --- | --- |
| Docking shell | Panels, views, layout persistence | imgui-java, Swing/JavaFX |
| Scene hierarchy | Selection, transforms, hierarchy commands | Custom scene model plus ECS adapters |
| Property inspector | Reflection or schema-driven component editors | Jackson, ImGui property widgets |
| Asset browser | Import metadata, thumbnails, drag and drop | Java NIO, Gradle, custom cache |
| Viewport | Render pass and camera gizmos | LWJGL context or embedded libGDX |
| Timeline | Tracks, curves, preview, undo/redo | Custom model plus JGraphT for graph tools |
| Console | Structured logs, commands, replay | SLF4J, Logback |
| Build and profile | Diagnostics and automated validation | JUnit, JFR, async-profiler |
| Collaboration | Locks and change review | Git integration, file identity, project index |

## Catalog

### Math and data

| Project | Works with | Purpose |
| --- | --- | --- |
| [JOML](https://github.com/JOML-CI/JOML) | LWJGL, libGDX | Fast, allocation-conscious vectors, matrices, quaternions, and geometry math |
| [Apache Commons Math](https://commons.apache.org/proper/commons-math/) | Both | Numerical algorithms, linear algebra, optimization, and statistical utilities |
| [JGraphT](https://jgrapht.org/) | LWJGL, libGDX | Graph models and algorithms for dependency graphs, level graphs, and editor tooling |

### Engine systems and runtime

| Project | Works with | Purpose |
| --- | --- | --- |
| [LWJGL](https://www.lwjgl.org/) | LWJGL | Platform, windowing, graphics, audio, compute, and native interop foundation |
| [libGDX](https://libgdx.com/) | libGDX | Application lifecycle, platform abstraction, assets, input, audio, and rendering primitives |
| [FastUtil](https://fastutil.di.unimi.it/) | LWJGL, libGDX | Primitive collections for low-allocation caches and high-volume runtime data |
| [Eclipse Collections](https://github.com/eclipse-collections/eclipse-collections) | LWJGL, libGDX | Rich, efficient collection APIs for engine and tooling code |
| [SLF4J](https://www.slf4j.org/) | LWJGL, libGDX | Stable logging facade for runtime modules and editor processes |
| [Logback](https://logback.qos.ch/) | LWJGL, libGDX | Configurable console and file logging backend |
| [Caffeine](https://github.com/ben-manes/caffeine) | LWJGL, libGDX | High-performance content caches for editor and runtime services |

### Scene and entity systems

| Project | Works with | Purpose |
| --- | --- | --- |
| [Ashley](https://github.com/libgdx/ashley) | libGDX | Lightweight entity-component-system framework |
| [gdx-lml](https://github.com/czyzby/gdx-lml) | libGDX | Scene2D markup and template utilities |
| [Artemis-ODB](https://github.com/junkdog/artemis-odb) | LWJGL, libGDX | High-performance entity-component-system library |

### UI and editor tooling

| Project | Works with | Purpose |
| --- | --- | --- |
| [Scene2D](https://libgdx.com/wiki/graphics/2d/scene2d/scene2d) | libGDX | Built-in UI and scene graph toolkit |
| [VisUI](https://github.com/kotcrab/vis-ui) | libGDX | Polished Scene2D widgets and UI themes |
| [LML](https://github.com/czyzby/gdx-lml) | libGDX | Build Scene2D interfaces from markup |
| [imgui-java](https://github.com/SpaiR/imgui-java) | LWJGL, libGDX | Dear ImGui bindings for native Java applications |
| [JavaFX](https://openjfx.io/) | LWJGL, libGDX | Desktop-native editor shell, controls, CSS, and embedded tooling |
| [FlatLaf](https://www.formdev.com/flatlaf/) | Swing editor | Modern cross-platform Swing themes and controls |
| [Swing](https://docs.oracle.com/javase/tutorial/uiswing/) | LWJGL, libGDX | Mature desktop controls for editors, inspectors, and standalone tools |

### Graphics and shaders

| Project | Works with | Purpose |
| --- | --- | --- |
| [LWJGL](https://www.lwjgl.org/) | LWJGL | OpenGL, Vulkan, EGL, and other low-level graphics bindings |
| [JglTF](https://github.com/javagl/JglTF) | LWJGL | Loading and inspecting glTF 2.0 scenes and resources in Java |
| [libGDX](https://libgdx.com/) | libGDX | Sprite batches, meshes, shaders, cameras, 2D/3D rendering, and post-processing primitives |
| [gdx-freetype](https://libgdx.com/wiki/extensions/gdx-freetype) | libGDX | Generate bitmap fonts at runtime from FreeType-supported font files |
| [gdx-gltf](https://github.com/mgsx-dev/gdx-gltf) | libGDX | Import and export glTF 2.0 scenes, materials, animations, and IBL |

### Physics and simulation

| Project | Works with | Purpose |
| --- | --- | --- |
| [box2d-light](https://github.com/libgdx/box2d-light) | libGDX | 2D dynamic lighting for Box2D games |
| [libGDX Box2D](https://libgdx.com/wiki/extensions/physics/box2d) | libGDX | Java wrapper for the Box2D rigid-body physics engine |
| [Bullet](https://github.com/libgdx/libgdx/wiki/Bullet-Physics) | libGDX | Java wrapper for 3D rigid and soft-body physics |
| [jolt-jni](https://github.com/stephengold/jolt-jni) | LWJGL, libGDX | Java JNI bindings for Jolt Physics |

### Input and devices

| Project | Works with | Purpose |
| --- | --- | --- |
| [GLFW](https://www.glfw.org/) | LWJGL | Window, context, keyboard, mouse, and gamepad APIs |
| [gdx-controllers](https://libgdx.com/wiki/input/controllers) | libGDX | Cross-platform game controller support |
| [LWJGL Vulkan](https://www.lwjgl.org/) | LWJGL | Vulkan bindings and platform integration |

### Audio

| Project | Works with | Purpose |
| --- | --- | --- |
| [OpenAL](https://www.openal.org/) | LWJGL | 3D positional audio, effects, and music playback |
| [libGDX Audio](https://libgdx.com/wiki/audio/audio) | libGDX | Platform abstractions for sound effects and music |

### AI and navigation

| Project | Works with | Purpose |
| --- | --- | --- |
| [gdxAI](https://github.com/libgdx/gdx-ai) | libGDX | Steering behaviors, behavior trees, state machines, and pathfinding |

### Scripting and automation

| Project | Works with | Purpose |
| --- | --- | --- |
| [Luaj](https://github.com/luaj/luaj) | LWJGL, libGDX | Java-based Lua VM for scripts, data, behavior, and modding |
| [LuaJIT](https://luajit.org/) | LWJGL, libGDX | Native Lua option when the engine owns JNI or FFI integration |
| [Kotlin](https://kotlinlang.org/) | LWJGL, libGDX | Typed gameplay logic, DSLs, and editor automation |
| [Groovy](https://groovy-lang.org/) | LWJGL, libGDX | Dynamic scripting and Gradle-integrated build automation |
| [JavaParser](https://javaparser.org/) | LWJGL, libGDX | Parse, inspect, and transform Java sources for tooling |
| [ClassGraph](https://github.com/classgraph/classgraph) | LWJGL, libGDX | Fast classpath scanning for plugins, components, and editor discovery |

### Networking

| Project | Works with | Purpose |
| --- | --- | --- |
| [libGDX Net](https://libgdx.com/wiki/networking/networking) | libGDX | HTTP, sockets, and basic platform networking |
| [KryoNet](https://github.com/EsotericSoftware/kryonet) | LWJGL, libGDX | TCP/UDP client-server networking and object serialization |
| [Netty](https://netty.io/) | LWJGL, libGDX | Scalable event-driven network protocol implementation |

### Assets and serialization

| Project | Works with | Purpose |
| --- | --- | --- |
| [AssetManager](https://libgdx.com/wiki/managing-your-assets) | libGDX | Built-in asynchronous asset loading, dependencies, and disposal |
| [Kryo](https://github.com/EsotericSoftware/kryo) | LWJGL, libGDX | Fast Java object and network protocol serialization |
| [Jackson](https://github.com/FasterXML/jackson) | LWJGL, libGDX | JSON, YAML, and other structured data serialization |
| [TOML](https://github.com/tomlj/toml4j) | LWJGL, libGDX | Configuration and project metadata with a human-readable format |

### Developer workflow and profiling

| Project | Works with | Purpose |
| --- | --- | --- |
| [VisualVM](https://visualvm.github.io/) | LWJGL, libGDX | Heap, thread, CPU, and runtime diagnostics |
| [async-profiler](https://github.com/async-profiler/async-profiler) | LWJGL, libGDX | Low-overhead CPU and allocation profiling |
| [JDK Flight Recorder](https://openjdk.org/jeps/328) | LWJGL, libGDX | Continuous production profiling and event recording |
| [JUnit 5](https://junit.org/junit5/) | LWJGL, libGDX | Unit and integration testing |
| [TestFX](https://github.com/TestFX/TestFX) | JavaFX editor | Automated JavaFX editor UI testing |

### Platforms and packaging

| Project | Works with | Purpose |
| --- | --- | --- |
| [GraalVM Native Image](https://www.graalvm.org/native-image/) | LWJGL, libGDX | Ahead-of-time native application builds |
| [jpackage](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jpackage.html) | LWJGL, libGDX | Package Java applications and runtimes for desktop platforms |
| [Packr](https://github.com/libGDX/packr) | LWJGL, libGDX | Bundle JARs and a JVM into deployable platform archives |
| [Gradle](https://gradle.org/) | LWJGL, libGDX | Builds, dependencies, publishing, and platform-specific tasks |

### Testing and debugging

| Project | Works with | Purpose |
| --- | --- | --- |
| [JUnit 5](https://junit.org/junit5/) | LWJGL, libGDX | Unit testing and lifecycle hooks |
| [Mockito](https://site.mockito.org/) | LWJGL, libGDX | Mocking collaborators and isolating game logic |
| [JUnit Pioneer](https://junit-pioneer.org/) | LWJGL, libGDX | Useful JUnit extensions for environment and system tests |

## Choosing the right tool

| Need | Prefer |
| --- | --- |
| Maximum control over native APIs | LWJGL plus JOML |
| Build a custom runtime and scene model | LWJGL, Artemis-ODB or Ashley, JOML |
| Fast cross-platform 2D development | libGDX with Scene2D or Ashley |
| 2D rigid-body physics | libGDX with Box2D |
| 3D rigid-body physics | Jolt JNI or libGDX with Bullet |
| Immediate-mode debug UI | `imgui-java` |
| Declarative Scene2D UI | VisUI or gdx-lml |
| Complex gameplay state and NPC behavior | Ashley or Artemis-ODB with gdxAI |
| Server/client protocol code | Kryo, KryoNet, or Netty |
| Author a native desktop editor | imgui-java or JavaFX plus an LWJGL/libGDX viewport |
| Add designer scripting | Luaj or Kotlin |
| Build a scene or asset graph | JGraphT, Jackson/Kryo, a custom content registry |
| Profile CPU and memory | JFR, async-profiler, VisualVM |
| Deployable desktop builds | Gradle, jpackage, Packr, or Native Image |

## Starter stacks

### 2D LWJGL application

```text
LWJGL 3 + GLFW + OpenAL
JOML for math
imgui-java for development tools
JUnit 5 + Mockito for testing
Gradle for builds
```

### Cross-platform libGDX game

```text
libGDX + Scene2D or Ashley
gdxAI for behaviors and navigation
Box2D or gdx-gltf for the chosen game dimension
AssetManager for loading
JUnit 5 + Mockito for testing
Gradle for builds
```

### 3D desktop game

```text
LWJGL 3 + JOML
OpenGL or Vulkan
Jolt JNI or Bullet
glTF loading
imgui-java
Native packaging with jpackage or GraalVM
```

### In-house engine plus LWJGL editor

```text
LWJGL 3 + GLFW + JOML
First-party module system, ECS contracts, scene format, and render graph
Jolt JNI or Bullet
gdx-gltf or JglTF
imgui-java for docked tooling
Jackson/Kryo for versioned project and asset formats
Luaj or Kotlin for scripts
JGraphT for dependencies and graph views
JFR or async-profiler for diagnostics
Gradle plus JUnit 5 for pipeline and validation
```

## Adding a utility

Contributions should be specific, maintained, and useful to the LWJGL/libGDX ecosystem or to a custom engine/editor built on it.

Each entry should include:

- a descriptive name and stable project link;
- whether it targets LWJGL, libGDX, both, or engine/editor tooling;
- a short statement of its main purpose and integration role;
- whether it is better suited to runtime code, authoring tools, asset pipelines, or automation;
- relevant license, maintenance, and compatibility notes when known.

Suggested format:

```markdown
| [Project](URL) | LWJGL / libGDX / Both | What it adds and where it fits |
```
