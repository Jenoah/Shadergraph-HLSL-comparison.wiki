![Preview of HLSL and Shadergraph similar shaders](https://i.ibb.co/hft5PdJ/Header.png)

## Description

Within the Unity game engine in of which there are two primary approaches to creating shaders: Shadergraph, a node-based visual interface, and HLSL (High-Level Shader Language), a traditional text-based language. Understanding the performance characteristics and trade-offs between these two methods can developers determine which one to use in their projects.

This comparison tries to provide an overview of the performance between the two. Here the main focus is placed on FPS within a water shader that is created using the same techniques where possible. Here, both vertex and fragment shaders are used. This is tested within different scenarios to see where the performance might stop being / be negligible.

The ShaderGraph shader is built by combining multiple tutorials into one shader. These being:
* [Depth based colors](https://www.youtube.com/watch?v=gRq-IdShxpU) from [Unity](https://www.youtube.com/@unity)
* [Normal maps](https://www.youtube.com/watch?v=gRq-IdShxpU) from [Unity](https://www.youtube.com/@unity)
* [Vertex displaced waves](https://www.youtube.com/watch?v=gRq-IdShxpU) from [Unity](https://www.youtube.com/@unity)
* [Refraction](https://www.youtube.com/watch?v=91XXV6WtEbQ)  from [帕羅 Paro](https://www.youtube.com/@paro456).
* [Foam](https://www.youtube.com/watch?v=xJk8MKQDq2o) from [帕羅 Paro](https://www.youtube.com/@paro456).
* Fresnel

The HLSL shader is mainly created by translating the ShaderGraph nodes into HLSL code. For this, several resources where used too:
* [Fresnel](https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Fresnel-Effect-Node.html) from the [Unity Docs](https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Node-Library.html)
* [Accessing depth maps](https://forum.unity.com/threads/screenspace-uv.1207651/) from the [Unity Forum](https://forum.unity.com)

The source code for this project, including both shaders can be found [here](https://github.com/Jenoah/Shadergraph-HLSL-comparison).

**Evaluation proposal**: _Within Unity, build a (semi-)realistic water shader, including vertex- and fragment shaders in both HLSL and ShaderGraph using the exact same techniques where possible and compare their performance._

### Testing setup
These tests are all performed on a 2020 Mac mini with M1 chip, 16GB RAM and 8 CPU and GPU cores. This is all ran on MacOS Samona 14.5
Unity version 2022.3.24f1 has been used with URP 14.0.10. In order to measure the performance, a Unity asset called '[Graphy](https://assetstore.unity.com/packages/tools/gui/graphy-ultimate-fps-counter-stats-monitor-debugger-105778)' has been used, which shows several performance statistics, such as FPS and hardware usage.
No post-processing is present within the both scenes to keep the measurements aimed at the shaders as much as possible. All tests were run three times in order to get a more reliable result to draw conclusions and mitigate any outliers by external factors.

### Relevance
Unity has introduced Shadergraph in 2017 to make shaders more accessible its users without needing to code.
* Unity - Manual: using Shader graph. Retrieved June 14, 2024, from https://docs.unity3d.com/Manual/shader-graph.html

## Test 1 - Average FPS by water mesh count
Videogames that contain oceans often consist of multiple meshes which would allow for easier object culling. Therefore, this test compares the average FPS by the amount of said meshed.
The chart compares the average frames per second (FPS) for both versions of the water shader (HLSL and Shadergraph) across various plane mesh counts. The mesh counts tested are 1, 5, 10, 25, 50, and 100.

![Chart showing average FPS by the plane mesh count](https://i.ibb.co/yVvg5d2/Chart-1-Average-FPS-by-plane-count.png)

As the chart shows, both the HLSL shader and ShaderGraph shader show a downward trend in average FPS the more meshes are present in the scene. What is noticeable is that ShaderGraph shows a poorer performance all around. It starts with around 27 FPS lower than HLSL when having only one mesh present in the scene. Just like the HLSL version, the performance goes down the more meshes are present, although the ShaderGraph version decreases in FPS more rapidly ending at just 131 FPS on 100 meshes in contrast to HLSLs 200 FPS on 100 meshes.

This results in a conclusion that with ShaderGraphs performance declining more rapidly than HLSL, HLSL is a better fit as it is more efficient and scales better at a higher amount of meshes.

## Test 2 - Average FPS by vertex count on a single mesh
In the shader, the waves are displaced by their vertex. This essentially means that the more vertices that are present on the mesh, the higher detail waves with smoother edges are possible. This test increases the vertex count on a single mesh in order to measure the performance difference by each subdivision level of the mesh. The chart compares the average FPS for both versions of the water shader (HLSL and Shadergraph) across various vertex counts. The vertex counts tested are 4, 9, 81, 289, 1089, and 4225.

![Chart showing average FPS by vertex count of the plane mesh](https://i.ibb.co/z4k6Q7s/Chart-2-Average-FPS-by-vertex-count.png)

Although the increments of vertices does impact the performance, the loss of FPS is proportional to the subdivision count of the mesh. Both shaders show a slight decrease in FPS with only 2 FPS on HLSL and up to 21 FPS on ShaderGraph. Notice how ShaderGraph more suddenly drops in performance the more vertices are present, especially between the second-to-last and last metric with 15 FPS on average. This bigger drop is not present in the HLSL version where the difference in FPS between 4 and 4225 vertices is neglectable.
This concludes that the cost of vertex displacement is relatively low in both languages, especially when using HLSL.

## Conclusion
By running these tests, it can be concluded that there are significant differences between ShaderGraph and HLSL in terms of performance. HLSL consistently outperforms ShaderGraph, with a higher average FPS in both scenarios. When more performance is required due to the number of meshes or vertices, HLSL maintains a more stable and higher FPS, whereas ShaderGraph shows a more significant decline. Depending on the nature of the shader and what its goal is, ShaderGraph is still a good option as its performance varies per task.

These results can be taken into consideration whether to use the more user-friendly and accessible ShaderGraph for quick prototyping or the to choose HLSL when performance is more important.