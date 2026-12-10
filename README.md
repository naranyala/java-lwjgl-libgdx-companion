# Awesome Java LWJGL + libGDX Companion Utilities

A curated catalog of Java libraries and tools that extend [LWJGL](https://www.lwjgl.org/) and [libGDX](https://libgdx.com/) game development.

Use this repository to discover utilities by the problem they solve, the engine they support, and the role they play in a complete project.

## Contents

- [Core engines](#core-engines)
- [Catalog](#catalog)
  - [Math and data](#math-and-data)
  - [Scene and entity systems](#scene-and-entity-systems)
  - [UI and editor tooling](#ui-and-editor-tooling)
  - [Graphics and shaders](#graphics-and-shaders)
  - [Physics and simulation](#physics-and-simulation)
  - [Input and devices](#input-and-devices)
  - [Audio](#audio)
  - [AI and navigation](#ai-and-navigation)
  - [Networking](#networking)
  - [Assets and serialization](#assets-and-serialization)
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

## Catalog

### Math and data

| Project | Works with | Purpose |
| --- | --- | --- |
| [JOML](https://github.com/JOML-CI/JOML) | LWJGL, libGDX | Fast, allocation-conscious vectors, matrices, quaternions, and geometry math |
| [Apache Commons Math](https://commons.apache.org/proper/commons-math/) | Both | Numerical algorithms, linear algebra, optimization, and statistical utilities |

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
| Fast cross-platform 2D development | libGDX with Scene2D or Ashley |
| 2D rigid-body physics | libGDX with Box2D |
| 3D rigid-body physics | Jolt JNI or libGDX with Bullet |
| Immediate-mode debug UI | `imgui-java` |
| Declarative Scene2D UI | VisUI or gdx-lml |
| Complex gameplay state and NPC behavior | Ashley or Artemis-ODB with gdxAI |
| Server/client protocol code | Kryo, KryoNet, or Netty |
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

## Adding a utility

Contributions should be specific, maintained, and useful to one or both engine ecosystems.

Each entry should include:

- a descriptive name and stable project link;
- whether it targets LWJGL, libGDX, or both;
- a short statement of its main purpose;
- relevant license, maintenance, and compatibility notes when known.

Suggested format:

```markdown
| [Project](URL) | LWJGL / libGDX / Both | What it adds and where it fits |
```
