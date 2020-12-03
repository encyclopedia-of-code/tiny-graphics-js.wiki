# Minimal_Webgl_Demo
```javascript
class Minimal_Webgl_Demo extends Component
```
An extremely simple example of a `Component` class that sends one triangle's vertices to the GPU's buffers.
```javascript
render_animation( caller )
```
Every frame, simply draw at its default location one `Minimal_Shape`, a single triangle with hard-coded colors as expected by the `Minimal_Shader` we are using.

# Movement_Controls
```javascript
class Movement_Controls extends Component
```
`Movement_Controls` enables the user or player to move through your scene.  Both first-person and third-person style movement are supported via user interface controls. `Movement_Controls` attaches to a canvas as only a secondary `Component` meant to stack alongside other `Component` objects.  Rather than drawing anything, `Movement_Controls` renders to the control panel area.  Use it to manually move your camera, or possibly any other matrix, smoothly through your scene.  The key, mouse, and HTML button controls it generates help you explore in all directions.

The first person controls are locked by default.  This is to prevent the camera from unintended movement when the user hovers the mouse across the canvas while trying to do other things, such as page scrolling.  When the user presses "f", first person controls unfreeze.  The camera pans in whatever direction the mouse hovers off-center in the canvas.  Compared to video game FPS mouse controls, it is not quite the same.  In order for the rest of the page to remain usable, there is no capturing of the mouse's travel to restrict it to stay within the canvas; therefore some differences have been introduced to make up for cases when the canvas is not full-screen.  First, the camera pans continuously even while the mouse sits still on the same spot off-center, to ensure that the player can still pan forever in one direction without having to stop.  Secondly, a dead spot has been introduced in the center of the screen so that it is still easy for the player to stop panning.  If you are still getting used to it, try unlocking the first person controls with "f", then hover over the canvas to spin your view in one direction, and then move the mouse to the center of the canvas to stop.  Try focusing the center of view on various objects until it becomes comfortable.

Third person controls are turned on at all times.  The player must click and drag to use them.  The purpose is to spin a scene or object around a central point in order for the player to view it from all sides, like in traditional arcball camera systems.  Since the camera can also translate freely, the center of rotation is designed to stay with the camera.  By default, the center is wherever front of the camera's current center of view is facing.  A hard-coded distance of 25 units in front of the player is assumed to be the center of the scene.  At the moment there is no way to customize a precise center of rotation. If you want the player to use third person controls, you should try to design scenes so that they fit fully in view when the camera is facing them from 25 units away, and then point the camera there from that distance.

Internally, `Movement_Controls` points to a single matrix as its target.  It modifies the matrix continuously with user input.  By default, the pointer is assigned to the camera matrix in its `uniforms` object.  This default value can later be assigned to point elsewhere if you want.  You may direct `Movement_Controls` to give the user control over some other matrix instead---such as a matrix for drawing visible objects as opposed to cameras.  In that case, the value `uniforms.camera_transform` will be correctly updated with the value you want, and `uniforms.camera_inverse` won't be needed since only cameras would be interested in the inverse space.

Default values: 

```javascript
roll                    = 0;
look_around_locked      = true;
thrust                  = vec3 (0, 0, 0);
pos                     = vec3 (0, 0, 0);
z_axis                  = vec3 (0, 0, 0);
radians_per_frame       = 1 / 200;
meters_per_frame        = 20;
speed_multiplier        = 1;
mouse_enabled_canvases  = new Set ();
will_take_over_uniforms = true;
```
  
- `roll`:  User requested roll angle.
- `look_around_locked`:  Defaults to true so that first person camera panning is turned off initially; modify if you want the player to immediately be able to pan by hovering.
- `thrust`:  User requested translation vector along all requested axes.
- `pos`: Logged value of the current position of the camera, or origin of the coordinate system.
- `z-axis`: Logged value of the current direction forward from the camera / coordinate system.
- `radians_per_frame`:  Modify this constant to change the default speed of camera panning, or use the key controls to change speed real-time.
- `meters_per_frame`:  Modify this constant to change the default speed of camera travel, or use the key controls to change speed real-time.
- `speed_multiplier`:  The default speed factor that affects both rotational and translational speeds.
- `mouse_enabled_canvases`: The set of all canvases on the page that this `Movement_Controls` object watches for mouse interactions.
- `will_take_over_uniforms`:  Obsolete variable.

```javascript
set_recipient( matrix_closure, inverse_closure )
```
This function tells `Movement_Controls` to track a different external target matrix to modify.  Targets must be pointer references
made using javascript closures.

It may feel quite difficult to smoothly control drawn objects with `Movement_Controls` unless the real camera matrix is set to follow close behind the object. Otherwise, canvas/mouse motions may not correlate well to object motions once the object's coordinate system is rotated.
```javascript
reset()
```
Restores the initial state of tracking the `camera_transform`/`camera_inverse` matrix that Shaders use, stored in the `uniforms` object.
```javascript
add_mouse_controls( canvas )
```
Attach HTML mouse events to a particular drawing canvas.  Call this upon all canvases that are meant to share the same camera state.
```javascript
render_controls()
```
Set up the panel of interactive HTML elements and player controls for modifying and outputting the camera state.
```javascript
render_animation( context )
```
This is where the process of acting upon controls is executed on every frame.  By default, take over the `uniforms` object of whichever `Component` is the `caller`.  Begin modifying its matrix value according to user input.
