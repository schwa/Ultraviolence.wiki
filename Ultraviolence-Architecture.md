# Ultraviolence Architecture

## Quick Notes

Ultraviolence ("UV") is a Swift Package to provide a composable architecture on top of Metal.

Its design is loosely based on SwiftUI. UV `Elements` correspond to SwiftUI `View`s, and SwiftUI features like State, Environment and Bindings are also present in UV (`UVState`, `UVEnvironment`, `UVBinding`).

![alt text](Ultraviolence.png)

- TODO: Talk about Elements -> Graph/Nodes
- TODO: Talk about `_expandNode`, `_enter`, `_exit`
- TODO: Talk about Environment and the need for a global graph.
- TODO: Talk about problem with current architecture and how it smooshes graph expansion and rendering setup.
- TODO: Performance - purple triangles everywhere
- TODO: Talk about how UV is not as type safe as SwiftUI - because you can combine Elements in nonsensical ways.
- TODO: Future ideas. Shader graph - expose `MTLFunctionStitchingGraph` into UV.
