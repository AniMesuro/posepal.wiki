Welcome to the posepal wiki! Here you'll find more detailed information and documentation about how the plugin works and how to use it.

# Pose Options
Dealing with poses in their raw form might be a bit cumbersome, so there are some options you can select to achieve a specific goal faster.

## Update from template.
Keying manually when editing a pose doesn't inherit update_mode from template so if you want the pose to inherit the template's track update_mode and key transition you'll have to manually press this button. Only data that wasn't changed by you will be updated.

## Default update mode.
Sometimes when keying there will be tracks with an update_mode that doesn't make sense, like UPDATE_CONTINUOUS for the animation property (a String). To fix this you can press this to set all tracks to posepal's default update_mode values. 

## Ignore Scene pose.
Makes the PosePreviews only render properties from the actual pose, ignoring the properties inherited from the edited scene.

## Show bones.
Visually convert all Bone2Ds to Line2Ds so they can be visible on the preview (Requires that bone relationships are established in the poselib).

## Key template.
Keys the template pose for all properties not overriden by pose.

## Don't key on duplicate.
Ignores keying if there's a key at the inexact current time with the same value.

## Queue key at time button.
Queues keying of the selected scene's current pose at selected time, so the next time you key a pose the queued pose is keyed at the time you have queued it to.

## Batch key.
Opens a window you can select which Nodes and which properties to key at the same time.
This window stores unselected nodes data, so you can also select a specific group of Nodes, key specific properties to them and reselect all necessary Nodes you need.

## Misc.
The Misc column is made to separate testing and debug options from the others. Usually you won't need this as an user.
<p>The slice audio button will separate an audiofile into two offsetted to be cut in half.
<p>The dependency debug button will open the ResourceDependencyPopup when the usual ways don't work.
<p>Clear tracks will clear tracks.
<p>Sort tracks will sort tracks by node hierarchy.