# Physical Water Surface Documentation

**Physical Water Surface** is an easy to use and physically correct water shader for Unreal Engine 4 with great performance. It features a large database of wave spectra for different sea states, an automatic buoyancy system, seamless sea state transitions and extensive documentation.

Physical Water Surface is available **[here on the Unreal Engine 4 Marketplace](https://www.unrealengine.com/marketplace/physical-water-surface)**

To get **support**, ask a question [in the forum thread](https://forums.unrealengine.com/unreal-engine/marketplace/82554-physical-water-surface) or write an email to [therealtheokoles@gmail.com](mailto:therealtheokoles@gmail.com)

![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/PhysicalWaterSurface_DemoMap.gif)

-   **Realistic water motion:** A Gerstner Waves implementation using physically correct wave spectra
-   **Adaptive sea state:** Water motion adapts to selected wind speed (1 m/s to 35 m/s) and fetch length (50 km to 1500 km)
-   **Seamless Stea State Transitions:** Beautiful and completely smooth transitions between different sea states and wind directions
-   **High quality buoyancy system:** Physically accurate buoyancy that sets up automatically. Floating objects can fully interact with the UE4 physics system
-   **Great performance:** Buoyancy is implemented in Blueprint and can be automatically nativized to C++ code (verified to work with 4.14 and higher)
-   **Masking out water inside of boats:** A method is provided to hide water inside of boats
-   **Infinite Ocean System:** The water plane translates and scales with the camera, creating the impression of an infinite ocean
-   **Water Material tiles infinitely:** Use the supplied water plane mesh, or apply the water material to your own mesh
-   **Eight example maps are included** that show how all the different features work, making your first steps easy
-   **A player controlled boat is included** to get you started
-   **NavMesh is supported** and builds on the water plane
-   **Compatible with [Orbit Weather and Seasons](https://www.unrealengine.com/marketplace/orbit-weather-and-seasons)**
-   **Complete and and extensive documentation** available online before purchase (on this Wiki)

## Video Gallery

Watch all videos on my [YouTube channel](https://www.youtube.com/channel/UCKCvPFgQoADOoNdjmZOKPcA/videos):

[![](http://img.youtube.com/vi/Wwyw_Uw26DQ/0.jpg)](http://www.youtube.com/watch?v=Wwyw_Uw26DQ)
[![](http://img.youtube.com/vi/wI-bdmQCFN8/0.jpg)](http://www.youtube.com/watch?v=wI-bdmQCFN8)
[![](http://img.youtube.com/vi/80B0-GpPV2s/0.jpg)](http://www.youtube.com/watch?v=80B0-GpPV2s)

Here are some short high resolution videos hosted on Gfycat:

[![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Physical_Water_Surface_Demo_Map.jpg)](http://gfycat.com/ReliableWarlikeGull)
[![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Physical_Water_Surface_Floating_Box.jpg)](http://gfycat.com/SnivelingDeliciousAnteater)
[![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Physical_Water_Surface_Vehicle_Game.jpg)](http://gfycat.com/RepulsiveFriendlyKestrel)
[![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Physical_Water_Surface_Foam.jpg)](http://gfycat.com/ParallelIckyHarpyeagle)

## Customer Projects Gallery

This section is a showcase for projects that use Physical Water Surface.

### Britannic: Patroness of the Mediterranean

[Steam Page](https://store.steampowered.com/app/1259560/Britannic_Patroness_of_the_Mediterranean/)  
[Game Website](https://www.titanichg.com/britannicpotm)

[![](http://img.youtube.com/vi/sXWnh-5K0fE/0.jpg)](http://www.youtube.com/watch?v=sXWnh-5K0fE)
[![](http://img.youtube.com/vi/xCoLuEXOSBI/0.jpg)](http://www.youtube.com/watch?v=xCoLuEXOSBI)
[![](http://img.youtube.com/vi/vL5yOyC1uK0/0.jpg)](http://www.youtube.com/watch?v=vL5yOyC1uK0)
[![](http://img.youtube.com/vi/HhSsh1WqSsk/0.jpg)](http://www.youtube.com/watch?v=HhSsh1WqSsk)

### VR Helicopter Demo

[Website](http://www.visual-scale.de/vr-helicopter-demo/)

[![](https://i.vimeocdn.com/video/758908072_640.jpg)](https://vimeo.com/316764970)

## Getting Started
Watch [this short video](https://www.youtube.com/watch?v=Wwyw_Uw26DQ) to get started with Physical Water Surface. The video shows:
-   How to add the water surface to an empty level
-   How to add a mesh from the Content Browser and make it float
-   How to change wind speed and fetch length

<a href="http://www.youtube.com/watch?feature=player_embedded&v=Wwyw_Uw26DQ" target="_blank"><img src="https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Physical_Water_Surface_200px_play.jpg" alt="IMAGE ALT TEXT HERE" width="200" height="113" border="10" /></a>

Check out the demo maps that are included in the pack:

-   **DemoMap** is the scene from [this video](http://gfycat.com/ReliableWarlikeGull) demonstrating buoyancy for simple and complex objects
-   **AltArtStyle** is the scene from [this video](http://gfycat.com/SnivelingDeliciousAnteater) featuring a different water look with SSR, a quiet ocean and a floating box
-   **SeaStateTransitionsDemo** is the scene from [this video](https://www.youtube.com/watch?v=wI-bdmQCFN8) showing seamless transitions between different sea states
-   **WindSpeedsDemo** is the scene from [this video](https://www.youtube.com/watch?v=Woik6p983BE) showing different sea states depending on the selected wind speed and fetch length
-   **WindDirectionTransition:** In this map, a wind direction transition is demonstrated.
-   **SteerableBoat** is a map that shows how to set up a player controlled boat. The boat is controlled with the WASD keys, the space bar can be used to jump out of the water. The boat can interact with other objects that have simulate physics enabled.
-   **ManualPoints:** This map demonstrates the use of the Buoyancy Mode "Manual Points" that allows manually defining the points for buoyancy calculation.
-   **MaskedWater:** This map shows how to hide water inside of a boat.

Physical Water Surface comes with a ready to use **WaterPlane Blueprint** and a **Buoyancy Component** that makes objects float. The WaterSettings Blueprint controls the look of the waves.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/PWS_Blueprints.png) |
|:--:| 
| Blueprints and Buoyancy Component |

### How To Add Water To A Map
First, add a **WaterSettings** Blueprint to your level. This Blueprint manages the database of wave spectra and automatically writes the material parameters to the water material. You always need exactly one WaterSettings Blueprint in your level.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterSettings3.png) |
|:--:| 
| WaterSettings Blueprint Details Panel |

Next, add one or multiple **WaterPlane** Blueprints. You now have a working water surface! If you started with the default empty level, you should also add a SkyLight and a **PostProcessVolume** with FXAA enabled and Unbound set to true. If you are using 4.14 or higher, you need to manually select FXAA under **Project Settings** → **Rendering** → **Anti-Aliasing Method**.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterPlane.png) |
|:--:| 
| WaterPlane Blueprint Details Panel |

By default, the sea state is set to a **Wind Speed** of 10 m/s and a [**Fetch Length**](https://en.wikipedia.org/wiki/Fetch_%28geography%29) of 50 km. To change the sea state, just select different values in the Details panel of the WaterSettings Blueprint. Of course, you can also change these values from another Blueprint.

If the **Follow Camera** option in the WaterPlane Blueprint Details panel is set to true, the WaterPlane is automatically translated and scaled to create the impression of an infinite ocean. If you are creating a lake it's better to turn this option off and to create a custom water plane mesh with exactly the right size. If you enable this option, it's a good idea to check in Wireframe view mode if the automated scaling of the water plane works as intended.

Physical Water Surface comes with three different Material Instances that derive from the Water material:

-   **WaterInstance**
-   **WaterInstanceShiny**
-   **WaterInstanceAlternative**

To change the water material, select a different Material Instance in the Details panel of the WaterPlane Blueprint in your level. To tweak the look of the water surface, change the parameters of the Material Instance. 

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/PWS_Materials.png) |
|:--:| 
| Water Material and Material Instances |

### Lighting The Water Surface

The look of the water surface is heavily influenced by the surroundings, be it a sky sphere for an infinite ocean or the adjacent landscape of a lake. This is particularly true if you have a very reflective water material. In most of my demo videos there ist just a sky sphere and no other surrounding geometry, so I enabled the foam texture and the detail normal map to make the water surface look more interesting. A different approach is to make the water surface more reflective and to add [Reflection Capture Actors](https://docs.unrealengine.com/latest/INT/Resources/Showcases/Reflections/#reflectioncaptureactors) and have the look of the water be dominated by reflections. A good example for this water look is the Vehicle Game example from Epic (see also the tutorial below).

To get started with lighting, check out the demo Maps that are included. Here's the basic lighting setup that is used:

-   Use the **Sky Sphere** and **Light Source** from the Default empty map.
-   Change the Sun Brightness and the rotation of the directional Light Source to your liking.
-   Add a **Sky Light** with Source Type **SLS Captured Scene**. This will light the water surface and the floating objects from all directions.
-   Add a **Lightmass Importance Volume** and scale it up, for example by factor 50. In the Viewport, use the **Show** → **Vizualize** → **Volume Lighting Samples** option to make sure you have more than one sample in the volume. Lighting Samples usually are created in great number only above static surfaces, but the water surface is set to movable because of the Infinite Ocean System. When we make the Lightmass Importance Volume large enough, the engine will create some Lighting Samples scattered in the Volume. These are enough to light objects that are floating on the surface, even outside the bounds of the Volume.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/300px-WaterLighting.png) |
|:--:| 
| Basic Lighting Setup |

### Making An Object Float With The Buoyancy Component

Buoyancy is implemented as a [Blueprint Component](https://docs.unrealengine.com/latest/INT/Engine/Blueprints/UserGuide/Components/) that can be added to any Static or Skeletal Mesh. To use it, follow these steps:

1.  Set the Mobility of the Mesh to **Movable**. Dont skip this step!
2.  Click the **Add Component** button in the Details panel of your mesh and select the **Buoyancy Component**. The Buoycancy Component will appear in the Details panel.
3.  Click the Buoyancy Component in the Details panel and choose a **Buoyancy Mode**: **Single Points**, **Auto Points** and **Manual Points** are available. If you're using **Auto Points**, you can use the additional settings below to tweak the buoyancy motion.
4.  Hit **Play** to view the Buoyancy in action. If you click Simulate, the floating objects and the water surface will appear to be out of sync because the time nodes in the material and in Blueprint give different values in this case.

In **SinglePoint Mode**, the floating object will be fixed to a single point on the water surface. The translation and rotation of the object are directly taken from the output of the Gerstner equations, so all the other settings on the Buyancy Component have no effect. As a result, the object will just move with the water surface and rotate according to the local normal vector of the point on the water surface where it is located. This buoyancy mode is relatively cheap to calculate because the Gerstner equations need only to be evaluated at one point for each tick. However, the motion of the object will only be realistic for small objects, for example leaves or rubber ducks floating on the surface. For large objects like boats, you should use AutoPoints mode.

In **AutoPoints** mode, a [Physics Simulation](https://docs.unrealengine.com/latest/INT/Engine/Physics/) is performed. The buyant force on a number of points on the object is calculated and applied. The magnitude of the buoyant force depends on the depth of immersion of each point. The counteracting force is gravity that is automatically applied by the engine. The Buoyancy Component will automatically generate the coordinates for the points in **rectangular** or **elliptical** shape, taking into account the dimensions of the object. With the N **Points X** and **N Points Y** you can control the number of points that are generated. In elliptical mode, **N Points X** is the number of points in radial direction and **N Points Y** is the number of points in tangential direction. The buoyant force is scaled so that at a certain depth of immersion, an equilibrium exists. You can change how deep an object is submerged with the **Float Factor** parameter.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/BuoyancyComponent2.png) |
|:--:| 
| Buoyancy Component settings for a cube |

In the image on the right you can see the Buoyancy settings used for the large floating cubes in the [DemoMap](http://gfycat.com/ReliableWarlikeGull) that is included in the Physical Water Surface package. Rectangular Buoyancy Mode is obviously a good choice for cubes. Setting the number of points in X and Y direction to two will generate four points at the corners of the box.

To check the location of the calculated points, you can enable the **Draw Debug** option. In this mode, a small sphere is drawn at the coordinates of each points, and the length of the vertical arrows is proportional to the buoyant force. Use this mode to make sure that the number and shape of the generated points is as intended.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/BuoyancyVisualization.png) |
|:--:| 
| Buoyant Force Debug Visualization on a Boat |

If you set up Buoyancy for large objects that need to move in a certain way, you will probably need to tweak the parameters a bit to get the desired result. As an example, have a look at the parameters used for the boat in the DemoMap. With the **PointsScale** parameter (by default set to 0.8) you can scale the coordinates of the generated points inwards so that no points are located directly at the bounds of the object. This is usually desirable.

For the cubes, we have generated only four points. With PointsScale set to 1, these four points would be located exactly at the corners of the cube. This way, the buoyant force that exists at the center of the cube would be neglected completely. By scaling the points inwards a bit, we move them closer to the center. The hull of boats is usually bent, and with **PointsScale** set to 1 the outmost generated points would end up outside of the hull, where no buoyant force exists. It may also be necessary to adjust the **Linear Damping** and **Angular Damping** parameters, especially of you're dealing with very large or very small objects.

**Make sure to enable the [Nativize Blueprint Assets](https://docs.unrealengine.com/latest/INT/Engine/Blueprints/TechnicalGuide/NativizingBlueprints/) option that converts all Blueprints to C++. If you get an error while packaging, [please read this answer](https://wiki.unrealengine.com/index.php?title=Physical_Water_Surface#I_get_an_error_when_packaging_with_the_Nativize_Blueprint_Assets_option_enabled)**

The Buoyancy calculations are done in Blueprint on the CPU, so it is important to [keep an eye on CPU performance](https://www.unrealengine.com/blog/how-to-improve-game-thread-cpu-performance). You can use the **N Points Per Frame** and **N Frames Pause** parameters on the Buoyancy Component to improve performance. With the **N Points Per Frame** parameter you can limit the number of points that are updated each tick with the Gerstner equations. For the remaining points, the depth is updated with linear extrapolation from the last known values, which is much cheaper to calculate. To update all points each Tick with Gerstner equations, set **N Points Per Frame** to (N Points X) \* (N Points Y). With **N Frames Pause** set to 1, Gerstner calculations will only be performed every other Tick, if you set it to 2 only every third Tick and so on. To disable the pausing, set **N Frames Pause** to 0.

 **Manual Points** mode allows to manually define the points used for buoyancy calculation. The automatically created points in Auto Points Mode are always generated in a plane. This prevents the floating object from flipping upside down in most cases. However, sometimes you want an object to rotate freely, for example a floating box that is smashed around by the waves.

| <img src="https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/ManualPoints.png" width="364" /> |
|:--:| 
| Points in 3D space defined with Manual Points mode |

In **Manual Points** Buoyancy mode you can define the coordinates of the points that are used for the buoyancy calculation yourself. You can set the values in the Details panel, or from another Blueprint. Enter the coordinates in local object space. For an example, have a look at the demo map **ManualPoints** that is included with Physical Water Surface.

### Seamless Sea State Transitions

Physical Water Surface can do **seamless sea state changes**. This means that while the game is running, the wave parameters are manipulated in such a way that a seamless transition to a new sea state (defined by a new wind speed, new fetch length and new wind direction) is achieved in a given time. Watch this video to get an impression how the transitions look like:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=wI-bdmQCFN8" target="_blank"><img src="http://img.youtube.com/vi/wI-bdmQCFN8/0.jpg" width="240" height="180" border="10" /></a>

The map that was used to create this video is included with Physical Water Surface, it is named **SeaStateTransitionsDemo**. Have a look in the Blueprint **BP\_TransitionsDemo** in this map to see how the sea state transitions are triggered. The map **WindDirectionTransition** shows how to trigger a wind direction transition (See the **BP\_WindDirectionDemo** Blueprint for details).

To trigger a sea state transition, call the **ChangeSeaState** function of the WaterSettings Blueprint. The input arguments are:

-   New Wind Speed (in m/s)
-   New Fetch Length (in km)
-   New Wind Direction (in degrees)
-   Transition Time (in seconds)
-   Transition Quality

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/ChangeSeaState2.png) |
|:--:| 
| Triggering a seamless sea state transition |

If the new values for wind speed and fetch length are very different, it is advisable to to get there with multiple small steps, meaning multiple consecutive calls to the **ChangeSeaState** function that each change the sea state just a bit. This way the transition will look more natural because the algorithm only needs to figure out a good transition for values that are not too different.

The minimum **TransitionTime** that should be used depends on how much wind speed and fetch length are changing. As you can see in the video above, in some cases 10 seconds are enough to get a nice-looking transition. However if you can, you should use higher values to make the transition look more natural. If you change the Wind Direction by a large amount, make sure that the Transition Time is long enough.

With Update 4 of Physical Water Surface, the performance of sea state transitions was improved. If you need to improve the performance further, you can select a lower **Transition Quality**. If you use a lower quality setting, the transition calculation will run at a lower frame rate than the game. When using a lower quality, you might see a judder in the water motion during the transition.

If you want to delay execution of the subsequent code until the transition has finished, add a delay node after the Change Sea State node.

### Setting Up A Player Controlled Boat

The **SteerableBoat** map that is included with Physical Water Surface shows how to set up a player controlled boat. The boat is controlled with the WASD keys, the space bar can be used to jump out of the water. The boat can interact with other objects that have **simulate physics** and **collision** enabled. Everything is set up in the **PawnBoat** Blueprint. You can use this Blueprint as a starting point for your player controlled boat. Never try to set the location or rotation of the boat directly. Instead, use the **Add Force/Torque/Impulse at Location** Blueprint nodes.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=80B0-GpPV2s" target="_blank"><img src="http://img.youtube.com/vi/80B0-GpPV2s/0.jpg" width="240" height="180" border="10" /></a>

### Querying The Wave Height From Blueprint

If you turn to the right in the DemoMap, you will discover three small Blueprints floating in the water. These are example Blueprints that show you how to query the height and speed of the water surface.

The **WaterLocation** Blueprint shows how to query the location of a point on the water surface, given the coordinates (X,Y) of the initial position. Just call the function **Calculate Delta Only** of the WaterSettings Blueprint with (X,Y) as input, and the 3D delta vector with the shift is returned. If you also need the normal vector calculated, call the function **Calculate Delta Normal** instead.

The **WaterHeight** blueprint calculates the wave height at a fixed point (X,Y). In this case, it is necessary to store the Delta value from the last tick in a variable.

The **WaterSpeed** Blueprint calculates the vertical speed of the water surface at a point (X,Y) and displays an arrow proportional to the speed.

| <img src="https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterLocation2_large.png" width="663" /> |
|:--:| 
| Querying the location of a point on the water surface |

### Hiding water inside of boats

If no special measures are taken, water will also appear inside of boats. The water material of Physical Water Surface is set to Blend Mode *Masked*, and is already prepared in such a way that water **can be easily masked inside of floating objects**.

This method makes use of [Mesh Distance Fields](https://docs.unrealengine.com/en-US/Engine/Rendering/LightingAndShadows/MeshDistanceFields). Specifically, we use the the fact that the DistanceToNearestSurface material node returns a negative distance inside of a mesh. The water material detects this and masks the water accordingly. To see this effect in action, have a look at the Map **MaskedWater** that comes with Physical Water Surface. After enabling Mesh Distance Fields, you should see that the water inside the boat disappears. The image on the left shows how the effect looks like.

To make use of Mesh Distance Fields, you need to enable the option "Generate Mesh Distance Fields" the Project Settings first. See [here for a guide how to do this.](https://docs.unrealengine.com/en-US/Engine/Rendering/LightingAndShadows/MeshDistanceFields#EnablingDistanceFields)

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/MaskedWater.jpg) |
|:--:| 
| Water is hidden inside of a boat |

Here is a step by step guide how to mask out water inside of boats:

1. Enable **Generate Mesh Distance Fields** in the Project Settings, then restart the Editor.

2. You need to **create another mesh** that has the same size as the boat, but that is *not* hollow. This mesh will be used to generate the Mesh Distance Fields. The image below shows the example meshes that come with Physical Water Surface. The boat on the left is not hollow, **all water inside this mesh will be masked**. The mesh on the right is the one that will be visible.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/BoatMeshes.jpg) |
|:--:| 
| Distance Field Replacement Mesh (left) and visible mesh (right) |

3. In the Details Panel of the original boat mesh, choose the boat mesh that is *not* hollow as **Distance Field Replacement Mesh**. The image below shows the setup.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/ReplacementMesh.png) |
|:--:| 
| Selecting a Distance Field Replacement Mesh that is not hollow |

4. Make sure that **Affect Distance Field Lighting** is enabled on the boat. You can disable this option on all other StaticMeshes to improve performance.

5. Use the **Show → Visualize → Mesh Distance Fields** option in the Viewport to check that the boat does not appear to be hollow. The image below shows how the Mesh Distance Fields should look like.

After completing these steps, the water inside of the boat will be masked out automatically by the water material.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/MeshDistanceFields.jpg) |
|:--:| 
| Mesh Distance Fields of a boat |

In some cases it is possible that some water is still visible inside the boat, especially if the hull of the boat is very thin. This happens when the resolution of the Global Distance Field is not fine enough to capture the hull of the ship accurately. If you have this problem, you can try to use the console command r.AOGlobalDFResolution to increase the Global Distance Field Resolution ([see here](https://forums.unrealengine.com/development-discussion/rendering/91831-distance-field-resolution-change-not-working)).

### Network Replication

This section provides a guideline how to implement Network Replication with Physical Water Surface. The water material already comes with a Material Parameter **TimeOffset** which is needed for Network Replication of the water motion. Several users of Physical Water Surface have successfully used Network Replication in their projects.

**Wave Parameters** are material parameters that are written to a Material Parameter Collection, and are read by the water material. These parameters are constant (unless a sea state transition is going on), so normally they are just written once to the Material Parameter Collection On Begin Play.

The state of the water motion (World Position Offset of the water material) depends on the Wave Parameters and on the time. To be precise, on the time output of the **Time** node in the GerstnerWaveCum Material Function. For buoyancy, the Gerstner equations are evaluated also in Blueprint, using the time from the **Get Game Time in Seconds** Blueprint node. When the game is running, this node outputs the same time as the **Time** material node, so water motion and buoyancy are synchronized.

To replicate the water motion, we need to make sure that all clients use the same Time value in the GerstnerWaveCum Material Function. To make this happen, the GerstnerWaveCum Material function contains a Material Parameter **TimeOffset** (that defaults to 0) which is added to the output of the **Time** node. When the game starts, you need to calculate the offset between server time and client time and write the difference to the Material Parameter TimeOffset (in the Material Parameter Collection **WaveParameters**). From time to time you should recalculate the time offset and update the TimeOffset parameter, to make sure that there is no time drift.

If you use Buoyancy, a good strategy is to calculate the motion of floating objects on the server, this way it is ensured that the motion is identical on all clients.

### Compatibility with Orbit Weather and Seasons

I've collaborated with the developer of [Orbit Weather and Seasons](https://www.unrealengine.com/marketplace/orbit-weather-and-seasons) to make his weather system and Physical Water Surface compatible. With this compatibility, changing the cloud density will automatically also trigger a sea state transition if you use both systems together.

After adding **Orbit Weather and Seasons** and **Physical Water Surface** to your project, open the **BP_Orbit Blueprint** (located in Game/Orbit/Blueprints) and look for the code in the comment box titled **Physical Ocean Surface Compatibility** (it is connected to the EventTick node). The screenshot below shows the code was prepared to link Orbit Weather and Seasons and Physical Water Surface.

| [![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Compatibility_1.png)](https://raw.githubusercontent.com/Theokoles/PhysicalWaterSurface/master/img/Compatibility_1.png) |
|:--:| 
| This Blueprint connects Orbit Weather and Seasons and Physical Water Surface (click to enlarge) |

Modify the Blueprint as shown in the screenshot below. You need to add a Node **Get All Actors of Class WaterSettings** ans a **Cast to WaterSettings** node. Then add three ChangeSeaState nodes and enter different values for **Wind Speed** and **Fetch Length**.

| [![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Compatibility_2.png)](https://raw.githubusercontent.com/Theokoles/PhysicalWaterSurface/master/img/Compatibility_2.png) |
|:--:| 
| This Blueprint connects Orbit Weather and Seasons and Physical Water Surface (click to enlarge) |

After modifying the Blueprint, open the level **PWS+OrbitExampleMap** (located in Game/Orbit/Maps). Add a WaterSettings Blueprint from Physical Water Surface to the level. Then delete the actor **REPLACEWITHWATERPLANE** and add a WaterPlane actor from PhysicalWater Surface at the same Z location (Z = -22990). Next, set the **ChangeSeaStateWithCloudDensity?** of the BP_Orbit Blueprint to true. Now the cloud density will automatically also trigger a sea state transition, as shown in the following video:

[![](http://img.youtube.com/vi/dCfl4UYgjII/0.jpg)](https://www.youtube.com/watch?v=dCfl4UYgjII)