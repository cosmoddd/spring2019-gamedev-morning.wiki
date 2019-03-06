
Select the shapes you want to join and select the 'Join' button.  **There's no limit to the number of objects you can have in a Blender file, but to keep draw calls low and frame rates smooth in Unity, try to combine your objects and materials into bigger, more unified geometry whenever possible.**  

![](https://i.imgur.com/abP37h2.jpg)

Once that's done, you'll see that your shapes have all joined to the last shape selected

![](https://i.imgur.com/OrgD3JC.png)

Now go to the Materials tab in Blender.  You'll probably see one or no materials, but in my case I've created two materials.
<br>
![](https://i.imgur.com/ApqQtYZ.png)
<br>
You can create more by pressing the 'Add New Materials' slot.
<br>
![](https://i.imgur.com/P001A6W.png)
<br>
With the material selected, I can now 'apply' materials to my shapes.
<br><br>
In Face Select mode, select the faces you want to apply the material to.

![](https://i.imgur.com/HDzxdyz.jpg)

**Make sure your shading mode is set to 'LookDev' so you can see the changes.**

![](https://i.imgur.com/WArmMmR.png)


Then assign the materials you want, and they should work as intended.
<br>
![](https://i.imgur.com/vNSqo3D.png)
<br>
Export your mesh as an .fbx.  **If you have a camera and a light in your scene, you can delete them.**

![](https://i.imgur.com/z2mG5Ra.png)

In Unity, drag your .fbx file into the scene.  It will probably look like this:

![](https://i.imgur.com/9KY59n9.png)

**At this point, I like to override Blender's materials with Unity's, since the FBX files have their own materials 'baked in' to the .fbx file and you have more flexibility with Unity's materials and shaders.**<br><br>
I also like to sort my materials by, well, materials (wood, metal, leather, etc).<br>

UV mapping should work 1:1, so any UV editing you did in blender will appear the same way in Unity.

![](https://i.imgur.com/22TCm2L.png)

Up next.. UV Mapping