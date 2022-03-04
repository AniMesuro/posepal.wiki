An example template of how a poselib works in the backend.
Version < 1.0
```javascript
available_res_id: 1 # Available id to append to resourceReferences_path.
resourceReferences_path: {0: ['res://*.png']} -- Custom Resource references to make resource files moving possible.
filterData: { -- Stores direct poses
	'none': null -- Serves only as a tag to ignore filters.
	'head': { -- Filter poses are called by names instead of ids.
		"TTorso/Head": {
		}
	}
templateData: { -- Stores direct poses
	'default': {} -- Default template has no 
	'head': { -- Filter poses are called by names instead of ids.
		"TTorso/Head": {
			"texture":
				'valr': 0 -- Resource ref id (custom, not from godot)
				'out': 0.0 -- Transition out
				'upmo' -- Track update_mode
		}
	}
PoseData: { # Stores collections
	'default': { # Stores subcollections
		'default': [ # Stores Poses
			{ -- [0] Pose ID = position in array
				"_name": 'idle' -- custom pose name
				"TTorso/TArm/Barm": { -- NodePath from scene owner
					"rotation_degrees": { -- Property path
						"val": 180 --  Value of key
						"out": .7 -- Transition of current key
						"in": 0 -- Transition of previous key
					}
				},
				"Head/Eyes": { -- NodePath from scene owner
					"texture": { -- Property path
						"val": "res://assets/example_rig/head/eyes_open_left.png" -- Value of key
						"out": 0 -- Transition doesn't matter as texture can't interpolate
						"in": 0 -- Transition doesn't matter as texture can't interpolate
					}
				}
			}
		]
	} 
}
```
