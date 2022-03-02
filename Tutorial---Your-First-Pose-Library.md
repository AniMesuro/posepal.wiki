To begin using posepal for your own scenes and rigs, you should try something simpler.
Let's minimize it to a stick figure. For this you'll need in your scene:
- 2 Sprites for the left and right arms.
- 2 Sprites for the left and right legs.
- 1 Sprite for the head and 1 Sprite for the torso.
- 1 AnimationPlayer.

</p>

After you drew them, position them in the scene so that it looks like a stickman. <p>
Select the offset for each sprite so that the Sprite rotates from the joint. Now pose the rig in a rest pose.


Open the AnimationPlayer then rest Animation.<p>
Press the record key icon, then the position and rotation icon.
Select all the rig's Sprites and press the key icon.

Now Open the poselib tab and select the scene. Select the 'none' filter, default template and default collection. </p>

Click New Pose button. It will open an Animation resource where it manages the pose. </p>

Select all the rig's Sprites and press the key icon.
Rotate some of the sprites so the stickman will be in a weird pose.
Press Save Pose.


Now if you press on the Pallete tab you'll see the new pose was generated.<p>

If you select the AnimationPlayer and press the pose thumbnail you'll see the pose be keyed.

If you want to make more complex rigs, you should read
[Godot's tutorial on Cutout Animation](https://docs.godotengine.org/en/stable/tutorials/animation/cutout_animation.html)
