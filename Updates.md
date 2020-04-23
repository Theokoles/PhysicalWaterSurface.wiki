# Initial Release: May 11, 2016

# Update 1: June 21, 2016

### Fixed Problem: Water Surface looks noisy/shimmering far away

The left picture shows the old look, the right picture shows the updated version:

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/FoamNoiseComparison.jpg) |
|:--:| 
| Original look (left) and improved look (right) |

### Fixed Problem: Repeating foam texture visible when camera is far away

The foam texture is now modulated randomly so that it is not repeating any more. Also, the foam can be faded out at a certain distance. The left picture shows the old look, the right picture shows the updated version:

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/FoamMudulationComparison.jpg) |
|:--:| 
| Original look (top) and improved look (bottom) |

### New example map is included that shows how to set up a player controlled boat

The boat is controlled witht the WASD keys, the space bar can be used to jump out of the water. The boat can interact with other objects that have simulate physics enabled.

[![](http://img.youtube.com/vi/80B0-GpPV2s/0.jpg)](http://www.youtube.com/watch?v=80B0-GpPV2s)

### New Buoyancy Mode "Manual Points" that allows manually defining the points for buoyancy calculation

The automatically created points in Auto Points Mode are always generated in a plane. This prevents the floating object from flipping upside down in most cases. However, sometimes you want an object to rotate freely, for example a floating box that is smashed around by the waves. In the new Manual Points Buoyancy mode you can define the coordinates of the points that are used for the buoyancy calculation yourself. You can set the values in the Details panel, or from another Blueprint. A new example map **ManualPoints** is included with a box that has manually defined buoyancy points:

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/ManualPoints.png) |
|:--:| 
| Manual definition of Buoyancy Points |

# Update 2: February 7, 2017

### Seamless Sea State Transitions

It took some time to implement, but I think the results speak for themselves. With the new ChangeSeaState function of the WaterSettings Blueprint you can trigger completely smooth transitions between different sea states within a given transition time. Check out this video to see what the transitions look like:

[![](http://img.youtube.com/vi/wI-bdmQCFN8/0.jpg)](http://www.youtube.com/watch?v=wI-bdmQCFN8)

All that is needed to trigger a sea state transition is this Blueprint code:

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/ChangeSeaState2.png) |
|:--:| 
| Triggering a seamless sea state transition |

### Support for Blueprint Nativization to C++

This update fixes a bug that prevented successful packaging with [Nativize Blueprint Assets](https://docs.unrealengine.com/en-us/Engine/Blueprints/TechnicalGuide/NativizingBlueprints) enabled. I've verified that Blueprint Nativization works now with engine versions 4.14 and 4.15. [For more information see here](https://github.com/Theokoles/PhysicalWaterSurface/wiki/Frequently-Asked-Questions#can-i-use-the-nativize-blueprint-assets-option-when-packaging-to-convert-all-blueprints-to-c-code).

### Support for NavMesh

The WaterPlane Blueprint that comes with Physical Water Surface now supports NavMesh. If you place a Nav Mesh Bounds Volume in the map, NavMesh will build on the water surface.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterNavMesh.jpg) |
|:--:| 
| NavMesh building on the water surface |

### Bugfixes

- Buoyancy Blueprint: PointsOffset was only applied for PointsShape Ellipse, not for PointsShape Rectangular
- Buoyancy Blueprint: Debug visualization doesn't show an arrow pointing down any more when a point is above the water surface
- Buoyancy Blueprint: Fixed a bug that caused an error message in the output log each frame

### Improvements

- Performance improvements of Buoyancy Component Blueprint
- Improved steering when going backwards with the player controlled boat in the example map SteerableBoat
- Normals of the water material can be faded out in the distance, reducing flickering on the water surface far away. This can be controlled with the new Material Parameters NormalsBlendRadius and NormalsStrengthDistance
- Increased default movement speed of detail normals to make the water look more fluid
- Wave parameters have been updated to be more random, resulting in a more natural water motion

# Update 3: February 9, 2018

### Bugfix for the Buoyancy Blueprint

This update fixes the following bug: When the water plane was placed at a height different from Z=0, it could occur that the floating objects wrongly received a large vertical acceleration during the first tick of the game and were sent flying upwards into the sky. Now, the Buoyancy Blueprint performs a special check to make sure this does not happen any more.

# Update 4: April 5, 2018

### Performance Improvements

[The DemoMap with 9 floating objects](http://gfycat.com/ReliableWarlikeGull) now runs at a frame rate of 180 FPS. Without any floating objects, the water surface runs at over 300 FPS. [Details about the performance benchmark can be found here.](https://github.com/Theokoles/PhysicalWaterSurface/wiki/Frequently-Asked-Questions#how-is-the-performance)

### Hiding Water inside of Boats

A method is provided to mask out water inside of boats, making use of [Mesh Distance Fields](https://docs.unrealengine.com/en-us/Engine/Rendering/LightingAndShadows/MeshDistanceFields) (Blend Mode Masked). A new Map MaskedWater is included that demonstrates the setup.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/MaskedWater.jpg) |
|:--:| 
| Water is hidden inside of a boat |

### Sea State Transitions Performance Improvements

​​​​​​​The code for sea state transitions has been optimized. The impact on performance while a Sea State Transition is running has been reduced a lot. Additionally, the ChangeSeaState function now has a new input TransitionQuality, where a lower transition quality can be selected to improve the performance even more. A lower transition quality means that the transition calculation (not the game) runs at a lower frame rate.

### Wind Direction Transitions

The wind direction can now be changed while the game is running. Use the the input NewWindDirectionDegrees of the ChangeSeaState function to trigger a wind direction transition. To set the initial wind direction use the Wind Direction variable of the WaterSettings Blueprint. The new map WindDirectionTransition demonstrates how a wind direction transition is performed. [For details see the documentation about sea state transitions.](https://github.com/Theokoles/PhysicalWaterSurface/wiki#seamless-sea-state-transitions)

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/ChangeSeaState2.png) |
|:--:| 
| Triggering a seamless sea state transition |

### Material Parameter Collection is used for Wave Parameters

The architecture of Physical Water Surface has been updated to make use of a Material Parameter Collection to store the wave parameters that drive the WaterMotion material function. This change simplifies a lot of things, for example it is now easier to use the WaterMotion material function in other materials.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterMotion.png) |
|:--:| 
| WaterMotion Material Function |

### Network Replication: New Wiki Chapter and TimeOffset Material Parameter

This new material parameter is needed when Physical Water Surface is used with Networking and the water motion needs to be replicated. [A new section in the wiki about networking](https://github.com/Theokoles/PhysicalWaterSurface/wiki#network-replication) explains how to use this parameter.

### Events when entering and leaving the Water

Two events HasEnteredWater and HasLeftWater are provided in the Buoyancy Blueprint that are triggered when a a floating objects enters or leave the water.

### Improvement of WaterHeight, WaterLocation and WaterSpeed Blueprints

The three Blueprints WaterHeight, WaterLocation and WaterSpeed (that demonstrate how to query the position and speed of the water surface) have been improved. Now, these Blueprints also detect the Z coordinate of the water surface and are always displayed correctly on the water surface.

### Water Plane Collision Settings

The collision settings of the WaterPlane Blueprint have been adjusted. Collision responses are now disabled for everything except Vehicle (otherwise Nav Mesh doesn't build on the water surface). This prevents problems in some cases, for example when a ThirdPersonCharacter was placed in the map the old collision setting caused problems.

# Update 5: April 15, 2018

### Prevented "changes to source content files detected" message

After adding Physical Water Surface to a project, a little message appeared in UE4 in the bottom right corner of the screen saying "3 changes to source content files have been detected...". The correct button to click here was "Don't Import" (which was somewhat counterintuitive). Clicking the "Import" button would result in Physical Water Surface not working correctly in some cases. This update prevents the message from appearing at all.

### Enabled Auto-Exposure

This gives a more consistent look between all Engine versions.