Welcome to the posepal wiki! Here you'll find more detailed information and documentation about how the plugin works and how to use it.

# Pose Options
Dealing with poses in their raw form might be a bit cumbersome, so there are some options you can select to achieve a specific goal faster.

## Update from template.
Keying manually isn't tracked by posepal so if you want the pose to inherit the template's track update mode and key transition you'll have to manually press this button. Only data that wasn't changed by you will be updated.

## Ignore Scene pose.
Makes the PosePreviews only render textures from the pose, ignoring the textures from the edited scene.

## Key template.
Keys the template pose for all properties not overriden by pose.

## Don't key on duplicate.
Ignores keying if there's a key at the inexact current time with the same value.

## Queue key at time button.
Queues keying the edited scene's pose at selected time, so the next time you key a pose the queued pose is keyed at the time

## Batch key.
Opens a window you can select which Nodes and which properties to key at the same time.
This window stores unselected nodes data, so you can also select a specific group of Nodes, key specific properties to them and reselect all necessary Nodes you need.

## Misc.
The Misc column is made to separate testing and debug options from the others. Usually you won't need this as an user.
The slice audio button will separate an audiofile into two offsetted to be cut in half.
The dependency debug button will open the ResourceDependencyPopup when the usual ways don't work.