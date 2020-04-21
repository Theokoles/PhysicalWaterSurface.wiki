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
| Blueprints and Buoyancy Component|