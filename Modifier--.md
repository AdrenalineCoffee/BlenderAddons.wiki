This plugin adds the functionality of copying modifiers to all objects without replacing other plugins.
Compatible with Blender 2.91 or higher.

Main Features:
1. Copy all plugins from active object to all selected ones
2. Preparation of hardsurf meshes for export to other programs in 1 click

![изображение](https://user-images.githubusercontent.com/11166272/219106026-01e926ab-ea82-4fdc-a186-9b8857d19579.png)

After installing the addon, you will have two buttons in the modifiers panel(Add To Selected, Export Modifier)
* Add To Selected - copies all modifiers from the active object to all selected ones, works both with mesh objects and with curves, etc. If the selected object already has one of the copied modifiers, then it is not applied.

https://user-images.githubusercontent.com/11166272/219113573-bbb9bd28-8dc7-4d7c-830d-886cf77e9a17.mp4

* Export Modifier - prepares your mesh for export to other programs for subsequent baking.
 >  1. Add modifier Triangulate
>   2. Add modifier Weighted Normal (Keep Sharp)
>   3. Auto smooth 180°
>   4. Apply Scale
>   5. Mark all seams as sharp(for current HardSurf baking)
