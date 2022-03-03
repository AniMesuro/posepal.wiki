As of now there's not a lot of testers so best practices are not a defined thing.\
These are just practices that I've found to fit my needs.

# Scene Structure:
The scene structure really depends on your rig's assets, so this is just an example to take reference from.
```TorsoBottom
 TorsoTop
  Neck
   Head
    Ebrow
    Eyes
    Mouth
    Fringe
  LArmTop
   LArmBottom
    LHand
  RArmTop
   RArmBottom
    RHand
 LLegTop
  LLegBottom
   LFeet
 RLegTop
  RLegBottom
   RFeet
```
The nodes that should be rendered on top are the most deep nested.


# Batch Key consistent properties.
Some templates and poses need to be complex with a lot properties so they don't end up posing half-way throw and the previous pose bleeds throw the current one.\
By keying only the necessary properties you save space in disk and file reading time.

### position, rotation_degrees: (all)
`TorsoBottom TorsoTop Neck Head Ebrow Eyes Mouth
Fringe LArmTop LArmBottom LHand RArmTop
RArmBottom RHand LLegTop LLegBottom LFeet RLegTop
RLegBottom RFeet`\
Rotation is probably the most changed property in a pose.\
Position changes more when switching to a different direction.

### texture, offset:
`TorsoBottom TorsoTop Neck Head Fringe LArmTop LArmBottom LHand RArmTop
RArmBottom RHand LLegTop LLegBottom LFeet RLegTop
RLegBottom RFeet`\
A texture may change its pivot when rotating.

### z_index:
`LArmTop LArmBottom LHand RArmTop RArmBottom RHand
LLegTop LLegBottom LFeet RLegTop RLegBottom RFeett`\
When the rig rotates a side gets closer and the other farther.

### visible:
`LArmTop RArmTop LLegTop RLegTop Ebrow Eyes Mouth
Fringe`\
In full side poses (left and right) the opposite side won't show up.

### flip_h*:
`RHand LHand`\
This really depends on your rigs assets. If you have a separate folder for each hand you problably won't need flip_h,
but if you reuse the same folder and flip horizontally you can get away with using less drawings.