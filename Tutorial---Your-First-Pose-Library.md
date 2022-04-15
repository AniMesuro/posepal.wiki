Before starting to use posepal you should be able to know the basics of cutout animation rigging.
[Godot's tutorial on Cutout Animation](https://docs.godotengine.org/en/stable/tutorials/animation/cutout_animation.html)
You can replace the RemoteTransform2D with regular Sprites and just fix the z_index instead if you already know what you're doing.

posepal is a bit complex, but for the first rig you make you should try to use the minimum functionality possible.
</p>
To test some functionality you need to have an AnimationPlayer in your scene.
For safety, let's create a rest animation.
Open the AnimationPlayer then ann an Animation called RESET.<p>
Press the record key icon, then the position and rotation icon.
Select all the rig's Sprites and press the key icon.

Now Open the 'PoseLib' tab and select the scene. Select the 'none' filter, default template and default collection. </p>

Click New Pose button. It will open an Animation resource where it manages the pose edition. </p>

Select all the rig's Sprites and press the key icon.
Rotate some of the sprites so the stickman will be in a weird pose.
Press Save Pose.

Now if you press on the posepal Pallete tab you'll see that the new pose was generated.<p>

If you select the scene AnimationPlayer and press the pose thumbnail you'll see the pose be keyed at a selected time.

If you want to make more complex rigs, you should take note on the example rig found in the `_example_rig_godette` folder.
