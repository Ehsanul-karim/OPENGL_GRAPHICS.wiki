**This page comprehensively demonstrates the 3D Model City project, detailing its components, objects, lighting effects, and animations.**
***

## Bird’s Eye View of the Project
The project includes static models, animated entities, and dynamic lighting setups to simulate a real-world city environment. 
* `W`, `A`, `S`, `D` keys are used to navigate the camera for movement.<br>

Here is an entire view of the project from a flying bird. 
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.1.png" height="300px">
</div>

## Geometric Objects
The city consists of various 3D objects constructed using fundamental geometric shapes:
### Cube-Based Objects:
Cubes were used for buildings and basic structures. 
* For Window Animation, `Comma (,)` is used to open/close house windows.<br>

<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.2a.png" height="250px" border="1"/>
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.2b.png" height="250px" border="1" />
</div>

### Cylindrical & Conical Objects:
Represent trees, car wheels and other cylindrical objects.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.3a.png" height="250px"/>
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.3b.png" height="250px"/>
</div>

### Spherical Objects:
Used in streetlights and decorative objects.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.4.png" height="250px"/>
</div>

### Fractal Trees:
Implemented using recursive techniques to generate realistic trees.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.5.png" height="350px">
</div>


### Blender Models:
Some 3D assets were designed and imported from Blender.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.6a.png" height="250px"/>
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.6b.png" height="250px"/>
</div>

## Lighting Demonstrations
Lighting plays a crucial role in enhancing realism in the scene. The following lighting techniques were applied:
### Point Lights: 
Point light creates localized illumination effects. 
- `Num1` to `Num4` can be used to switch the four point lights situated at the four corners of the house.<br>

The figure below shows the scene when only Point Light No `2` is activated.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.7.png" height="375px"/>
</div>

### Spotlights
Spotlights were used for car headlights and streetlamps.
- `E` for the car headlight, `Comma` (,) for the streetlamps, and `Num8` for the field's flaglight.<br>

The figure below shows the scene when the spotlight on road lampposts & car headlights is on.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.8a.png" height="350px">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.8b.png" height="350px">
</div>

### Directional Light 
Directional light simulates sunlight and ambient illumination.
 - `Q` for toggling directional light (sunlight effect).<br>

The figure below shows the scene when only directional light is on.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.9.png" height="375px">
</div>

## Shading Techniques
Different shading models were implemented for surface realism. To achieve smooth transitions and realistic rendering, the following techniques were incorporated:
### Phong Shading:
Phong Shading-based blending effect ensures smooth lighting calculations per pixel.
- `O`, `P` for Phong shading.<br>

The figure below shows blending with Phong shading.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.10.png" height="375px">
</div>

### Gouraud Shading:
Gouraud Shading-based blending effect calculates lighting per vertex and interpolates across surfaces.
- `K`, `L` for Gouraud shading.<br>

The figure below shows blending with Gouraud shading.
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.11.png" height="375px"/>
</div>

### No Light Shading:
No light-based blending effect demonstrates how the scene appears without any lighting effects.
- `F`, `G` to toggle light shader effects.<br>

The figure below shows blending with no light shading. 
<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.12.png" height="375px"/>
</div>

## Animations in the Scene
The scene contains interactive and animated components, including:

### Moving Cars:
Vehicles dynamically move through the city roads.
* For Vehicle Control, `Num8` (to move forward) and `Num2` (to move backward) are used.<br>

<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.13.png" height="375px">
</div>

### Walking Pedestrians:
Animated characters simulate a real-world environment.
* For Pedestrian movement, `Up/Down Arrow` keys may get pressed.<br>

<div align="center">
<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.14.png" height="375px">
</div>


## Snapshots from different points of view
### Scene 1 of the 3D model city 
|<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.15.png" height="375px">|
|-----------|

### Scene 2 of the 3D model city 
|<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.16.png" height="400px">|
|-----------|


### Scene 3 of the 3D model city
|<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.17.png" height="400px">|
|-----------|


### Scene 4 of the 3D model city
|<img src="https://github.com/Ehsanul-karim/OPENGL_GRAPHICS/blob/main/2.18.png" height="400px">|
|-----------|
