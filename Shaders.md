# Shaders

## How GPUs work in general:

Every time the graphics card (GPU) draws a shape for us in WebGL, it will run two programs: The vertex shader, then the fragment
shader. That's their order. The code for both shader programs is just a string when you deal with it in JavaScript;
later, at runtime, you will send it to the graphics card. Once the shaders arrive, both get compiled and linked by the
GPU hardware, and then are ready to use.

All that shader programs do is to answer these questions:

- Vertex Shader: Given all the points defining a shape, where should they land onscreen this time?
- Fragment Shader: Given all the pixels overlapped by a triangle, what determines their colors?

In the simple case, the vertex shader just relocates each given 3D point by applying the final matrix product to it. In
the simple case, the fragment shader just compares some vectors (normal, light, and camera vectors) originating out of any
given pixel on the shape's surface to come up with a final color. Both shaders could get arbitrarily more complicated, because they're
programs.

The vertex shader program works on "each" vertex in your shape, and the source code will only mention one vertex, in
a variable like `position`.  Therefore, it's almost like you have a whole lot of vertex program instances running at once
to process all your vertices, with each program getting its own value of the `position` variable. Likewise for the fragment
 shader, which works on "each" pixel in a triangle (and the
source code again only mentions one), so you might be tempted to think of billions of processors each running your
fragment shader program, each upon a different pixel. It would take a huge number of processors; there are a lot of pixels to process per triangle, multiplied by how many triangles per shape, multiplied by how many shapes per scene, even including all the ones that overlap!  

That's too many.  You don't really have that many processors.  Instead, think of it this way: You have one GPU. It runs your vertex shader program, but it runs it on your whole
vertex array *at once*. Every time you do an operation to access a per-vertex variable like `position`, the program
really accesses *all* the positions, creating an array of instances to store the result for each vertex. Every math
operation modifies each array element in lockstep. Likewise, think of the fragment shader as running operations on
every pixel at once in lockstep, coming up with colors for all of them.

The amount of shader "units" determines how parallel a GPU is. Each unit is probably not a complete processor, but just
more capacity to handle operations upon that many more array elements at once. Often there are too many vertices or
pixels to process, exceeding the number of shader units in the hardware, so GPUs usually stream in as many elements as
it can handle before going back for more. 

So the GPU works like this: the streaming pipeline gradually receives vertices, outputs triangles to the
fragment shader which streams in as many as it can process the pixels of, then finally outputs pixels. Remember to think of each GLSL instruction as executing on every array
index at once. In GLSL, any input data fields will appear to refer to just one element, but really they affect all the
stored vertices at once in parallel. Branching down different code paths per element index isn't impossible but it's
expensive (slow), because the hardware doesn't expect you to do it.

## Vertex Shaders

The purpose of this vertex shader program is to calculate the final resting place of vertices in screen coordinates.
Each vertex starts out in local object coordinates and then undergoes a matrix transform to land somewhere onscreen, or
else misses the drawing area and is clipped (cancelled).

Note that the GPU always adjusts the final point values from the vertex shader. In fact, it does a few extra
invisible steps with your vertex output:

1. When your vertex shader outputs a position, the GPU first adjusts it with the "perspective division", which
compensates for any desired vanishing point effects by modifying
the vector in a non-linear way that matrices cannot do.
2. Next, the GPU clips out any points that fall outside the range between -1 and 1 on multiple axes; those outside the
range will be off-screen and shouldn't be processed further.
3. Next, the GPU scales your point to the space of the viewport, using your viewport settings, so that it is expressed
in pixel coordinates on screen. Pixel coordinates tend to be large (think of your screen resolution), whereas before the
point was in a normalized space from -1 to 1 for easier clipping.
4. Next, multiple vertices are grouped together according to your index settings and chosen primitive type (usually triangles).
5. Next, the GPU determines which pixels are overlapped by each primitive shape. In a process called "rasterization", it
comes up with a discrete pixel list by stepping between the endpoints of a primitive.
6. Finally, as per-triangle pixel lists become ready, the GPU launches an instance of the "Fragment Shader" to act on
each pixel of each triangle. Moving on to the next phase of GPU drawing, the fragment program runs.

## Fragment Shaders

The fragment shader runs after the vertex shader. Its input is the full set of pixels that the GPU has determined
overlap one triangle. There are usually lots of triangles to draw and color, so the GPU will stream in the correct
pixel list from each one as they become available, as more vertex shaders finish finding out where triangles should land
on-screen.

The fragment shader fills in (shades) every per-pixel color (called fragments) overlapping where the triangle landed.
It retrieves different values (such as vectors) that are stored at three extreme points of the triangle, and then
interpolates the values weighted by the pixel's proximity to each extreme point, using them in formulas to determine
color. GLSL variables of type `varying` appear to have come from a single vertex, but are actually coming from all
three. When you ask for a given data field that was available at the vertices, what you get instead from a `varying`
field is a value that has been interpolated between the three values stored at vertices.

If you try to modify one of your `varying` fields with an assignment, you'll get an error.  Although they appear to be
variables, they actually are not!  Varyings are read-only.  That's because whenever you access a varying, it doesn't
directly pull out a value stored in a memory address somewhere, but instead performs a complex calculation, like calling
a function.  The function returns a weighted sum of three values stored at your three triangle corners. 

The fragment colors may or may not become final pixel colors; there could already be other triangles' fragments
occupying the same pixels. Instead, think of fragment colors as "candidiates" to become physical pixel colors on your
screen. After the fragment shader runs, the Z-Buffer test may be applied to see if the new triangle is closer to the
camera, and even if so, blending settings may interpolate some of the old color into the result. Finally, an image is
displayed onscreen!