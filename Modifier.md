
![Заставка](https://user-images.githubusercontent.com/11166272/219116767-0a350b00-3b65-4f21-93bf-38012882f25b.png)
   
This plugin adds the functionality of copying modifiers to all objects without replacing other plugins.
Compatible with Blender 2.91 or higher.

### Main Features:
1. Copy all plugins from active object to all selected ones
2. Preparation of hardsurf meshes for export to other programs in 1 click

![изображение](https://user-images.githubusercontent.com/11166272/219106026-01e926ab-ea82-4fdc-a186-9b8857d19579.png)

After installing the addon, you will have two buttons in the modifiers panel(Add To Selected, Export Modifier)
* Add To Selected - copies all modifiers from the active object to all selected ones, works both with mesh objects and with curves, etc. If the selected object already has one of the copied modifiers, then it is not applied.
[Video demonstration](https://youtu.be/Da7wgVKrhaQ)
* Export Modifier - prepares your mesh for export to other programs for subsequent baking (The model must be deployed before it can be unwrapped).
 >  1. Add modifier Triangulate
>   2. Add modifier Weighted Normal (Keep Sharp)
>   3. Auto smooth 180°
>   4. Apply Scale
>   5. Mark all seams as sharp(for current HardSurf baking)
![Screen](https://user-images.githubusercontent.com/11166272/219127373-d0fc4cfa-3c91-4184-a7db-ecc4f0daf9be.png)
