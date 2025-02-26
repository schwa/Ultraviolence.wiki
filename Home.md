# [Ultraviolence](https://github.com/schwa/Ultraviolence)

An _**experimental**_ declarative framework for Metal rendering in Swift.

See [Github Projects](https://github.com/users/schwa/projects/7) for current issues and tasks.

## Introduction

Ultraviolence ("UV") is a Swift Package that provides a composable architecture on top of Metal.

UV’s design loosely follows SwiftUI. UV Elements correspond to SwiftUI Views, including SwiftUI features like State, Environment, and Bindings (UVState, UVEnvironment, UVBinding). UV does not simplify Metal - you will still need a deep understanding of Metal to use it effectively. However, UV helps you skip many complex Metal setups and boilerplate code. It also enables you to compose multiple Metal render and compute pipelines to create a “render graph.”

UV is a “low-level” library rather than a game engine or a high-level graphics library. It provides a foundation for writing your graphics code but does not include a scene graph API or built-in shaders beyond example shaders (TODO: This may change in the future).

## Design

The basic building block of UV is the rather generically named Element protocol. Instances of Element can be almost anything, and UV provides many concrete Element types to express a Metal workload. Elements are very similar to SwiftUI Views. They have a body property that returns some Elements. The body property is a result builder that allows you to compose multiple elements together.

UV provides several "root" types, representing a render graph's root. You create instances to host the Elements representing your workload and actively run your workload. The two primary roots are RenderView, a SwiftUI view capable of hosting and rendering a render graph life, and OffscreenRenderer, a type capable of running a workload and rendering to an output texture or image.

Many concepts familiar to SwiftUI developers are present in UV. UVState, UVBinding, and UVEnvironment are analogs to SwiftUI's State, Binding, and Environment, respectively, and work similarly. UVEnvironment and its associated modifiers are the key mechanisms for passing data and configuration down the render graph.

![Comparison of UV code to traditional Metal code](Ultraviolence.png)

## Example

TODO: -

## Implementation

TODO:

## TODO List

- TODO: Provide examples.
- TODO: Talk about Elements -> Graph/Nodes
- TODO: Talk about _expandNode, _enter, _exit
- TODO: Talk about the Environment and the need for a global graph.
- TODO: Talk about the problem with current architecture and how it smooshes graph expansion and rendering setup.
- TODO: Performance - purple triangles everywhere
- TODO: Talk about how UV is not as type-safe as SwiftUI - because you can combine Elements nonsensically.
- TODO: Future ideas. Shader graph - expose MTLFunctionStitchingGraph into UV.

## Big Issues Remaining

- Async
- Modifiers
