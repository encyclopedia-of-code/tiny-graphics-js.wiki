## Note:  
Simply declaring any of the below shapes is all you need to do to enable usage in your program.  The constructor sets up everything about them.

```javascript
this.shapes.triangle = new Triangle();
```

You should only construct each type of `Shape` just ONCE throughout your program's execution.  In other words, declare every `Shape` in your scene's `init()` only.  Never create new shapes anywhere that repeats itself once per animation frame.  You don't want simple definitions to be re-created and re-transmitted every frame; your frame rate will drop severely.  

**WARNING:** ALL `Shape`, `Shader`, and `Texture` declarations should go inside of `init()`. To declare them elsewhere will result in serious damage to performance, since these objects are not intended to be transmitted to the GPU more than once (remember that `render_animation` is called every frame!). If a failure to heed this is detected, an error message results.

# Triangle
```javascript
class Triangle extends Shape
```
The simplest possible 2D Shape – one triangle.  It stores 3 vertices, each having their own 3D position, normal vector, and texture-space coordinate. See code comments for a guided explanation.

# Square
```javascript
class Square extends Shape
```
`Square` demonstrates two triangles that share vertices.  See code comments for a guided explanation.

On a square, or any planar surface, the interior edges don't make any important seams.  In these cases there's no reason not to re-use data that belongs to the common vertices between triangles.  The square can have four points instead of six, even though it consists of two triangles.  Vertex sharing makes all the vertex arrays (`position` , `normals`, etc) smaller and easier to fit into the graphics card cache.


# Tetrahedron
```javascript
class Tetrahedron extends Shape
```
`Tetrahedron` is our first 3D, non-planar shape.  This example demonstrates flat vs smooth shading.  A boolean argument selects flat or smooth shading, by using one of two possible implementations.   In the first version, four triangles share corners with each other.  In the second, corner points are not shared, but duplicated.  Unless we store duplicate points at each corner (storing the same `position` at each, but different `normal` vectors), the lighting will look "off".  To get crisp seams at the edges we need the repeats. See code comments for a guided explanation.

# Windmill
```javascript
class Windmill extends Shape
```
As our shapes get more complicated, we begin using matrices and flow control (loops) in our process, allowing us to generate non-trivial point clouds and connect them. There are other more common ways to make complex shapes in graphics, but matrices and loops are one way to generate more complex geometry quickly.  See code comments for a guided explanation.

```javascript
constructor( num_blades )
```
Provide the number of blades you wish for this little pinwheel shape to include.

# Cube
```javascript
class Cube extends Shape
```
`Cube` A closed 3D shape, and the first example of a compound shape (a `Shape` constructed out of other `Shapes`).  A `Cube` inserts six `Square` strips into its own arrays, using six different matrices as offsets for each square.

# Subdivision_Sphere
```javascript
class Subdivision_Sphere extends Shape
```
`Subdivision_Sphere` defines a ball (a spherical surface) with nice uniform triangles.  A subdivision surface ([see Wikipedia article](https://en.wikipedia.org/wiki/Subdivision_surface)) is initially simple, then builds itself into a more and more detailed shape of the same layout.  Each act of subdivision makes it a better approximation of some desired mathematical surface.  Between each step, we must project each new point onto that surface's known implicit equation.

For a sphere, we begin with a closed 3D simplex (a tetrahedron).  For each face, connect the midpoints of each edge together to make more faces.  Repeat recursively until you obtain the desired level of detail.  

Project all new vertices to unit vectors (onto the unit sphere).  Finally, group them into triangles by following the predictable pattern of the recursion.

```javascript
constructor (max_subdivisions)
```

Provide the desired number of subdivisions.  Providing zero will result in a plain regular tetrahedron.  Providing 5 will produce a fairly complex sphere with a sillhouette that almost looks perfectly circular instead of made up of line segments.  Passing in numbers much larger 5 will slow the program down, or eventually overflow your program stack due to recursion.  

```javascript
subdivide_triangle( a, b, c, count )
```
Recurse through each level of detail by splitting triangle (a,b,c) into four smaller ones.

See code comments for a guided explanation.

# Grid_Patch
```javascript
class Grid_Patch extends Shape
```
A grid of rows and columns you can distort. A tesselation of triangles will connect the grid points.  A certain predictable pattern of indices connects each triangle to its neighboring ones. 
 
 The distortion allows you to achieve results other than a flat sheet, depending on custom callbacks that you make.  Two callbacks allow you to dynamically define how to reach the next row or column.

For some interesting examples, see the demo called `Parametric_Surfaces` (currently the [main demo](https://encyclopedia-of-code.github.io/tiny-graphics-js/)).

```javascript
constructor (rows, columns, next_row_function, next_column_function,
                   texture_coord_range = [[0, rows], [0, columns]]) 
```

Specify the density of your grid by providing numbers `rows` and `columns`.  

Provide a callback `next_row_function()` that returns the `Vector3` coordinate location of the next row's first point.  The function should accept arguments like the following example:

```javascript
const row_operation = (s,p) => p ? Mat4.translation( 0,.2,0 ).times(p.to4(1)).to3()
                                       : initial_corner_point;
```

This callback's job is to define the entire first column (column zero) of points, by being called with different values of `s` and `p`.  Here, `s` is the current ratio of progress along the rows of the surface (standard s,t coordinate system, ranging from 0 to 1), and `p` is the previous row's `Vector3` coordinate point, which is `undefined` for the first row.  You must specify the point at row 0, column 0 yourself.  The first call to the row callback must not rely on a previous point existing, but all the rest can.  To make sure the first call works, if `p` is undefined you should provide some starting point.

The `next_column_function()` is very similar to the case for rows.  It returns the `Vector3` coordinate location of the next column's first point.  The function should accept arguments like the following example:

```javascript
const column_operation = (t,p,s) =>  Mat4.translation( .2,0,0 ).times(p.to4(1)).to3(); 
```

Where `s` is the same from before, but this time we're more interested in `t`, the current ratio of progress along the columns of the surface.  `Vector3` `p` is again the value of the previous point.  This time, you can always rely on `p` being defined, since the first column of points already exists, already consisting of all the points we created by calling `row_operation()`. 

Finally, argument `texture_coord_range` specifies the amount of times the texture image should repeat itself along your deformed sheet.  Pass in a pair of arrays, one per X and Y axis, with each array defining the minimum and maximum texture coordinate value.

```javascript
static sample_array( array, ratio )
```

One example of a callback function.  Only useful for certain shapes, but powerful nonetheless as a row or column operation. In a given `array` of points, interpolate the pair of points that our progress `ratio` falls between.

# Surface_Of_Revolution
```javascript
class Surface_Of_Revolution extends Grid_Patch
```
Creates a traditional [surface of revolution](https://mathworld.wolfram.com/SurfaceofRevolution.html) in graphics, a type of generalized cylinder.  In practice, this class wraps a `Grid_Patch` into a perfect circle.  Recall that a `Grid_Patch` is a curved sheet of triangles with rows and columns.

```javascript
constructor (rows, columns, points, texture_coord_range, total_curvature_angle = 2 * Math.PI)
```
To use, begin with an input array of `Vector3` coordinates called `points`, defining a 1D path curving through 3D space -- let each such point be a row.  The function will sweep that whole curve around the Z axis in equal steps, stopping and storing new points along the way; let each step be a column. Now we have a flexible "generalized cylinder" spanning an area until `total_curvature_angle`, which you can stop before 2*PI if you like.

The step size does not have to equal the amount of elements you included in `points`; therefore, you can include any numbers you want for `rows` and `columns`.  A sheet of that layout will be generated for you, even if some interpolation between your provided `points` is required.

# Regular_2D_Polygon
```javascript
class Regular_2D_Polygon extends Surface_Of_Revolution
```
Approximates a flat polygonal disk, or a circle when there are enough sides.  

Construct with desired `rows` and `columns`, as for `Grid_Patch`.  Texture coordinates are hard-coded to be centered on the image.

# Cylindrical_Tube
```javascript
class Cylindrical_Tube extends Surface_Of_Revolution
```
An open tube shape with equally sized sections, pointing down Z locally.

Construct with desired `rows` and `columns` and `texture_coord_range`, as for `Grid_Patch`.

# Cone_Tip
```javascript
class Cone_Tip extends Surface_Of_Revolution
```
Squares degenerate into triangles as they sweep around.
Note:  Touches the Z axis; squares degenerate into triangles as they sweep around.

Construct with desired `rows` and `columns` and `texture_coord_range`, as for `Grid_Patch`.

# Torus
```javascript
class Torus extends Shape
```
Build a donut shape.  Another example of a `Surface_Of_Revolution`, although it calls the class rather than inheriting.

Construct with desired `rows` and `columns` and `texture_coord_range`, as for `Grid_Patch`.

# Grid_Sphere
```javascript
class Grid_Sphere extends Shape
```
A sphere with lattitude / longitude divisions; this means geometric singularities exist at the mesh's top and bottom.  The low quality (thinness) of triangles near the top and bottom are something that is commonly avoided in graphics.  Subdivision_Sphere is a better alternative.

Construct with desired `rows` and `columns` and `texture_coord_range`, as for `Grid_Patch`.

# Closed_Cone
```javascript
class Closed_Cone extends Shape
```
Combine a cone tip and a regular polygon to make a closed cone.

Construct with desired `rows` and `columns`, as for `Grid_Patch`.  The flat part's texture alignment is hard coded.

# Rounded_Closed_Cone
```javascript
class Rounded_Closed_Cone extends Surface_Of_Revolution
```
A smoothed alternative to the previous shape, not built out of two separate sections.

# Capped_Cylinder
```javascript
class Capped_Cylinder extends Shape
```
Combine a tube and two regular polygons to make a closed cylinder. Flat shade this to make a prism, where #columns = #sides.

Construct with desired `rows` and `columns`, as for `Grid_Patch`.  The flat part's texture alignment is hard coded.

# Rounded_Capped_Cylinder
```javascript
class Rounded_Capped_Cylinder extends Surface_Of_Revolution
```
A smoothed alternative to the previous shape, not built out of two separate sections.

# Axis_Arrows
```javascript
class Axis_Arrows extends Shape
```
An axis set with arrows, made out of a lot of various primitives.  A good example of using compound shapes to reduce the amount of GPU draw calls necessary to draw lots of tiny shapes.

This shape is discussed in the demo called `Parametric_Surfaces` (currently the [main demo](https://encyclopedia-of-code.github.io/tiny-graphics-js/)).


# Minimal_Shape
```javascript
class Minimal_Shape extends tiny.Shape
```
A truly minimal triangle, with three vertices each holding a `Vector3` `position` and a `Vector4` `color`.  This shape is so simple that it includes no normal vector, so this shape must be drawn with `Basic_Shader` instead of `Phong_Shader`.
