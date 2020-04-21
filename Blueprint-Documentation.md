**Make sure to enable the [Nativize Blueprint Assets](https://docs.unrealengine.com/latest/INT/Engine/Blueprints/TechnicalGuide/NativizingBlueprints/) option that converts all Blueprints to C++. If you get an error while packaging, [please read this answer](https://wiki.unrealengine.com/index.php?title=Physical_Water_Surface#I_get_an_error_when_packaging_with_the_Nativize_Blueprint_Assets_option_enabled)**

### WaterSettings Blueprint

The **WaterSettings Blueprint** manages the database of wave spectra and automatically writes the material parameters to the water material instances. You always need exactly one WaterSettings Blueprint in your level.

**Wind Speed:** Select the wind speed you want (in m/s) and the corresponding wave spectrum will be applied automatically. Possible values are 1, 2, 3, 4, 5, 6, 7, 10, 15, 20, 25, 30 and 35 m/s.

**Fetch Length:** Select the [fetch length](https://en.wikipedia.org/wiki/Fetch_%28geography%29) you want (in km) and the corresponding wave spectrum will be applied automatically. Possible values are 50, 100, 300, 500, 750, 1000 and 1500 km.

**Random Phase Seed:** [Random Seed](https://docs.unrealengine.com/latest/INT/Engine/Blueprints/UserGuide/RandomStreams/#initialseed) for the water motion. Change this value to get a different random water motion when the game starts.

[Watch this video](https://www.youtube.com/watch?v=Woik6p983BE) to see some of the different sea states that are possible.

**Debug:** Draw debug messages on screen.

**Wind Direction:** Wind direction in degrees. To change the wind direction while the game is running don't set this parameter. Instead, use the **ChangeSeaState** Function.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterSettings3.png) |
|:--:| 
| WaterSettings Blueprint Parameters |

### WaterPlane Blueprint

You can add one or multiple **WaterPlane Blueprints** to your level. The WaterSettings Blueprint will find them automatically and write the Gerstner Wave Material Parameters to the [Dynamic Material Instances](https://docs.unrealengine.com/latest/INT/Engine/Rendering/Materials/MaterialInstances/#materialinstancedynamic) of the WaterPlanes.

**Material Instance:** Here you can change the Water Material Instance that is used. By default it is set to WaterInstanceShiny.

**RefreshMaterial:** Clicking this checkbox just causes the Construction Script of the Blueprint to be executed again. This sometimes helps if the water material does not update for some reason.

**Follow Camera:** Enables or disables the Infinite Ocean System. If set to true, the water plane is translated and scaled to create the impression of an infinite ocean. For lakes or other small water surfaces, it is better to set this to false and to create a water plane mesh that matches the shape of the lake.

**Height Zoom Factor:** If the Infinite Ocean System is enabled, the water plane is scaled up when the camera moves upwards. This factor influences how fast the plane is scaled up.

**MinimumHeight:** Minimum height of the camera above water plane assumed in the calculations of the Infinite Ocean System. Prevents scaling down the water plane too much when the camera is very close to the water surface.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterPlane.png) |
|:--:| 
| WaterPlane Blueprint Parameters |

### Buoyancy Component Blueprint

Add this [Component](https://docs.unrealengine.com/latest/INT/Engine/Blueprints/UserGuide/Components/) to any Static Mesh or Skeletal Mesh to make it float in a WaterPlane Blueprint. Don't forget to set the Mobility of the Mesh to Movable!

**Buoyancy Mode:** In **Single Point** mode the floating object is fixed to a single point on the water surface. Location and Rotation are taken directly from the coordinates and normal calculated with the Gerstner equations. This mode only looks good for small objects, but is relatively cheap to calculate. In **Auto Points** mode a [Physics Simulation](https://docs.unrealengine.com/latest/INT/Engine/Physics/) is performed. The buoyant force on a number of automatically generated points on the object is calculated and applied. The magnitude of the buoyant force depends on the depth of immersion of each point. The counteracting gravity force is automatically applied by the engine. In **Manual Points** mode, you can define the **Points** array yourself. Enter the coordinates either manually in the Details panel, or set the values from another Blueprint.

*Note: the following settings only have an effect in **Auto Points** and **Manual Points** mode:*

**Points Shape:** Defines the shape of the automatically generated points to be **rectangular** or **elliptical**. The point generation automatically takes into account the size of the mesh.

**Points Scale:** With this parameter (by default set to 0.8) you can scale the coordinates of the generated points inwards so that no points are located directly at the bounds of the object. For boats with a curved hull this parameters usually needs to be smaller than one to prevent points outside of the hull.

**N Points X** and **N Points Y:** Number of points that will be generated in X (or radial) and Y (or tangential) direction.

**Float Height:** Applies an offset to the Z coordinate of the generated points.

**Points:** In **Auto Points** mode, the coordinates of the points are set automatically. In **Manual Points** mode, you need to set them manually. Enter coordinates of the points in local object space, either manually in the Details panel or set the values from another Blueprint.

**Draw Debug:** Enables the debug visualization. The generated points visualized as points, and arrows are drawn proportional to the buoyant force.

**N Points Per Frame:** With this parameter you can limit the number of points that are updated each tick with the Gerstner equations. For the remaining points, the depth is updated with linear extrapolation from the last known values, which is much cheaper to calculate. To update all points each Tick with Gerstner equations, set **N Points Per Frame** to (N Points X) \* (N Points Y) if you're using PointsShape Rectangle and to (N Points X) \* (N Points Y) + 1 if you're using PointsShape Ellipse.

**N Frames Pause:** If this parameter is set to 1, the Gerstner calculations to update the points will only be performed every other Tick, if you set it to 2 only every third Tick and so on. To disable the pausing, set **N Frames Pause** to 0.

**Float Factor:** This parameter changes how how deep the floating object is submerged in the water.

**Linear Damping** and **Angular Damping:** The damping usually needs to be adjusted a bit for very large or very small objects.

**Drag Multiplier:** Floating objects also perform a subtle horizontal motion depending on the local horizontal water speed. Use this parameter to influence the horizontal drag force.

**Enable Buoyancy:** Enable and disable the buoyancy completely. To save CPU performance, it is a good idea to disable the buoyancy of objects that are not visible or far away. If you don't want to disable buoyancy completely, switching these objects to Single Point mode will also save some CPU performance.

**Points Offset:** Use this Vector2D to apply a horizontal offset to the automatically generated points.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/BuoyancyComponent2.png) |
|:--:| 
| Buoyancy Component Parameters |