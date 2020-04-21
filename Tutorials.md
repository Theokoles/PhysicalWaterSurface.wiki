# Improving an existing water material with Physical Water Surface

In this tutorial, we take the existing water material in the **Vehicle Game** example (available for free in the Launcher) and modify it so that the water motion is calculated with Physical Water Surface. Adding Physical Water Surface to your own project would follow a similar approach.

| <a href="http://gfycat.com/GrotesqueUnhappyAsiaticlesserfreshwaterclam" target="_blank"><img src="https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Vehicle_Game_Original.jpg" width="261" height="150" border="10" /></a> | <a href="http://gfycat.com/RepulsiveFriendlyKestrel" target="_blank"><img src="https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/Physical_Water_Surface_Vehicle_Game.jpg" width="261" height="150" border="10" /></a> |
|:--:|:--:|
| Original Water Material in Vehicle Game | Enhanced with Physical Water Surface |

1.  Create a new **Vehicle Game** project and add **Physical Water Surface**.
2.  Go to **Project Settings** → **Maps & Modes** → **Default Modes** and set **Default Pawn Class** and **HUD Class** both to **None**.
3.  Create a new Camera somewhere above the water surface and set **Auto Activate for Player** to **Player 0** in the Camera settings.
4.  Hit **Play** to make sure that the Camera activates and you can see the water surface.
5.  Click on the **Lake Static Mesh** and write down the **Z Location** (18110.822266 cm), then **delete** it from the level.
6.  Add the **WaterSettings** Blueprint from the Physical Water Surface folder to the level.
7.  Add the **WaterPlane** Blueprint from the Physical Water Surface folder to the level. In the Details panel, set the **Z Location** to 18110.822266 cm and set **Follow Camera** to false.
8.  Enable Wireframe view mode and move WaterPlane in X and Y direction until the high resolution center area of the plane is close to the camera.
9.  In the Details panel of the **WaterSettings** Blueprint, set **Wind Speed** to 1 (m/s) and **Fetch Length** to 50 (km).
10. Open the **M\_Water\_01** material that comes with Vehicle Game. Select all material nodes that are connected to the **Base Color**, **Metallic** and **Roughness** inputs and copy them to the clipboard (Ctrl+C).
11. Open the **Water** material that comes with Physical Water Surface. Paste the nodes from the clipboard (Ctrl+V). Connect the pasted nodes to the **Base Color**, **Metallic** and **Roughness** inputs of the Water material, replacing the original inputs. Leave the **Normal** and **World Position Offset** connected. Save the modified Water material.
12. Open the **WaterInstanceShiny** Material Instance in the Physical Water Surface folder and set **DetailNormalStrength** to 0.0 to get a smooth water surface.
13. Since we have pasted the **Vertex Coloer** material node, you can [paint foam](https://docs.unrealengine.com/en-US/Engine/UI/LevelEditor/Modes/MeshPaintMode/VertexColor/) on the water surface.
14. You're done! You now have a water surface with the original look, but with the water motion of Physical Water Surface.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/VehicleGameMaterialInputs.png) |
|:--:| 
| Inputs of the modified Water material |