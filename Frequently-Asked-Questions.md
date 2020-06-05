### Which engine versions are compatible?

Currently Physical Water Surface is developed in 4.10 and has been tested successfully with versions listed on the [Marketplace page](https://www.unrealengine.com/marketplace/en-US/product/physical-water-surface). If you are using 4.14 or higher, please make sure to read the information about Temporal AA below. If your water plane is gray after updating to 4.17 you can read below how to fix it.

### The water surface looks blurry when I use Temporal AA

If you have fine detail on the water surface, for example a fine normal map or a foam texture, FXAA tends to look better than Temporal AA. For this reason, most of my demo videos were created using FXAA. If you want to use Temporal AA, you should set **Project Settings** → **Engine** → **Rendering** → **Accurate velocities from Vertex Deformation** to true. This way, the water surface displacement will be properly taken into account for Temporal AA. If you are using an engine version between 4.10 and 4.13, you will find that FXAA is enabled in the **PostProcessVolume** that comes with the demo maps. If you are using 4.14 or higher, you need to manually select FXAA under **Project Settings** → **Rendering** → **Anti-Aliasing Method**. Beginning in 4.14, the Anti-Aliasing Method setting is no longer part of the **PostProcessVolume** settings, so it will be Temporal AA by default. Also, keep in mind that the Anti-Aliasing Method can change to Temporal AA when you update your project to 4.14.

### The water surface is gray and is not moving in engine version 4.17

If you encounter this behavior after updating your project to 4.17, here is how to easily fix it. Open the **Construction Script** of the **WaterPlane Blueprint** and add a **Make Literal Bool** node that is set to **True** and connect it to the **Update Wave Parameters** node. After compiling and saving this Blueprint, the water will be visible again. It seems that there is a bug in 4.17 that changes the default value from True to False, and adding the Make Literal Bool node fixes that.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/LiteralBool.png) |
|:--:| 
| Add a **Make Literal Bool** node like this |

**Please note:** With Update 4 of Physical Water Surface this function was removed from the construction script and the problem should not occur any more.

### Can I scale the water plane to adjust the size of the waves to the scale of my game?

The water equations are implemented under the assumption that one Unreal Unit (UU) is equal to one centimeter. If the objects in your game have a different scale, the size and speed of the waves will not be correct. You can't just scale the water plane because the shape of the waves is determined by equations, independent of the object scaling. In fact, the Infinite Ocean System (if enabled) is constantly scaling the water plane up and down depending on the camera height.

### Floating objects are not lit correctly

Since floating objects are moving, they can only be lit by dynamic lighting. Make sure you have a [Lightmass Importance Volume](https://docs.unrealengine.com/latest/INT/Engine/Rendering/LightingAndShadows/Lightmass/Basics/index.html#lightmassimportancevolume) that is large enough so that multiple Volume Lighting Samples are created inside the volume. It's a good idea to use the **Show** → **Vizualize** → **Volume Lighting Samples** option in the Viewport to make sure you have more than one sample in the volume.

In my tests, one Volume Lighting Sample inside a small Lightmass Importance Volume caused incorrect lighting. When I increased the size of the volume so that multiple samples appeared the lighting was correct. You don't need the Lightmass Importance Volume to cover the whole ocean because it will extrapolate the lighting outside of the volume.

### I see flickering or artifacts on the water surface

This is known to happen when World Position Offset is used to move the vertices of an object outside of the object bounds. The problem is that for a flat water plane mesh, the engine assumes that the bounds have close to zero vertical thickness. When World Position Offset is used to create waves, the vertices are moved far outside the bounds, leading to visual artifacts in some cases.

The solution is to increase the **Rendering** → **Bounds Scale** value in the options of the water plane Static Mesh until the artifacts disappear as [described here](https://answers.unrealengine.com/questions/121635/pillars-flickering-after-level-creation-tutorial.html). For a completely flat plane, you will need to put in a very high value. For this reason, the water plane Static Mesh that is included has a single out of plane face so that the engine calculates a higher thickness for the Static Mesh. With this Static Mesh, setting the Bounds Scale value to 10 is sufficient to prevent any artifacts.

In the demo maps that are included, this is all set up correctly and no visual artifacts should appear. If you create your own water plane Static Mesh, take care to set the Bounds Scale option to a high enough value. Enable the **Show** → **Advanced** → **Bounds** option to make sure the bounds are large enough to contain the waves.

### If I place a ThirdPersonCharacter Blueprint in the map, it starts to move horizontally at very high speed

To prevent this from happening, edit the WaterPlane Blueprint. Click on the WaterPlane StaticMeshComponent in the Blueprint Editor, and set the CollisionPreset to NoCollision.

### When the game starts, objects that have buoyancy enabled are shot upwards into the sky. This happens if the Water Plane is placed at a position with the Z coordinate not equal to zero

This bug was fixed in Update 3 of Physical Water Surface. Please update the Buoyancy Blueprint to the newest version.

### How do I enable SSR?

Actually, SSR are enabled by default, but Depending on the settings in the Water Material Instance and the lighting conditions, the SSR might not be visible. Check out the [AltArtStyle demo map](http://gfycat.com/SnivelingDeliciousAnteater) where the SSR are clearly visible.

### How is the performance?

I did performance tests on an AMD HD 6870 graphics card with the [DemoMap](http://gfycat.com/ReliableWarlikeGull) as Standalone Game with Smooth Frame Rate disabled, in fullscreen (Full HD) and Epic Scalability Settings. Here are the results:

-   DemoMap with 9 floating objects: 180 fps
-   DemoMap without floating objects: &gt;300 fps

For this test, the Buoyancy Blueprints were not [converted to C++ code](https://docs.unrealengine.com/latest/INT/Engine/Blueprints/TechnicalGuide/NativizingBlueprints/) (which would increase CPU performance).

The material stats are:

-   Info Base pass shader with static lighting: 1624 instructions
-   Info Base pass shader with only dynamic lighting: 1592 instructions
-   Info Vertex shader: 1237 instructions
-   Info Texture samplers: 10/16

### Does it contain C++ code?

No, everything is done in Blueprint.

### Can I use the Nativize Blueprint Assets option when packaging to convert all Blueprints to C++ code?

Yes, this is supported and has been verified to work with engine version 4.14 and higher. You should enable this option when packaging your project for a significant increase in buoyancy performance. If you get an error when packaging with this option enabled, please see the next question.

### I get an error when packaging with the Nativize Blueprint Assets option enabled

Update 2 of Physical Water Surface fixed a small bug that prevented successful packaging with Blueprint Nativization enabled. If you need to apply this bugfix to your project, here is how:

Open the WaterPlane Blueprint and search for the "Clamp (float)" Node. Change the Max value from 1e100000 to 1e10.

### How can I make the water transparent?

Currently, the water material is not transparent. This is planned for a future update of Physical Water Surface.

### Is the water motion deterministic?

By default, the water motion is identical every time the game starts. To get a different water motion every time the game starts, set the **Random Phase Seed** variable of the **WaterSettings** Blueprint to a random value when the game starts.

### Can I use NavMesh to create an AI controlled boat?

Yes, the WaterPlane Blueprint that comes with Physical Water Surface supports NavMesh. If you place a Nav Mesh Bounds Volume in the map, NavMesh will build on the water surface. Implementing AI for a boat is very similar to AI for a car, so [this tutorial can be helpful.](https://forums.unrealengine.com/showthread.php?25073-UPDATED-12-20-A-I-Templates-Bot-Car-amp-Flying-AI)

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterNavMesh.jpg) |
|:--:| 
| NavMesh building on the water surface |

### Does Physical Water Surface work in VR?

I've tested Physical Water Surface in VR using an Oculus Rift. Everything worked fine, the water motion looks great in VR. I suggest you try out the DemoMap using the VR Preview in the editor.