
Select the shapes you want to join and select the 'Join' button.  **There's no limit to the number of objects you can edit, but to keep draw calls low and frame rates smooth, try to combine your objects and keep your count low whenever possible.**  Once that's done, you'll see that your shapes have all joined to the last button selected

![](https://files.slack.com/files-pri/TFQKXPUP7-FGQM1RG9G/image.png)

Now go to the Materials tab inblender.  You'll probably see one or no materials, but in my case I've created two materials.
<b>
You can create more by pressing the 'Add New Materials' slot.
<b>

![](https://files.slack.com/files-pri/TFQKXPUP7-FGPUG3F0Q/image.png)

With the material selected, I can now 'apply' materials to my shapes.
<br><br>
In Face Select mode, select the faces you want to apply the material to.

![](https://files.slack.com/files-pri/TFQKXPUP7-FGQHMK003/image.png)

**Make sure your shading mode is set to 'LookDev' so you can see the changes. (edited) **



Pasted image at 2019-03-06, 9:36 AM 

Then assign the materials you want, and they should work as intended.
Export your mesh as an .fbx.  If you have a camera and a light attached, you can delete them.
Pasted image at 2019-03-06, 9:39 AM 

In Unity, drag your .fbx file into the scene.  It will probably look like this:
Pasted image at 2019-03-06, 9:41 AM 

At this point, I like to override Blender's materials with Unity's, since the FBX files have their own materials 'baked in' to the fbx file and you have more flexibility with Unity's materials and shaders.  That said, UV mapping should work 1:1, so any UV editing you did in blender will appear the same way in Unity.
Pasted image at 2019-03-06, 9:44 AM 

This is going into a Wiki - thanks for asking this question.  The entire class will benefit.
UV mapping / texture review will be next