## Description

Within the Unity game engine in of which there are two primary approaches to creating shaders: Shadergraph, a node-based visual interface, and HLSL (High-Level Shader Language), a traditional text-based language. Understanding the performance characteristics and trade-offs between these two methods can developers determine which one to use in their projects.

This comparison tries to provide an overview of the performance between the two. Here the main focus is placed on FPS within a water shader that is created using the same techniques where possible. Here, both vertex and fragment shaders are used.

Both shaders are written within Unity 2022.3.21f. No post-processing is present within the both scenes to keep the measurements aimed at the shaders as much as possible.

The Shadergraph shader is built by combining multiple tutorials into one shader. These being for the [coloring, normal maps and waves](https://www.youtube.com/watch?v=gRq-IdShxpU), [Refraction](https://www.youtube.com/watch?v=91XXV6WtEbQ) and [foam](https://www.youtube.com/watch?v=xJk8MKQDq2o). The source code for this project, including both shaders can be found [here](https://github.com/Jenoah/Shadergraph-HLSL-comparison).