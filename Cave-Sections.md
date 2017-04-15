## Overview

There are 5 basic cave segment types: 

X, T, L, I, Dead End

Each is based off of one of the Basic Cave Segments stored in the folder of that name. 

## How to add a segment

All cave segments that can be spawned need to be registered with the BP_CaveSpawner, within that blueprint there are a series of arrays for each kind of section (X,T,L,I,DE). When creating a section that should be generated when a cave section is needed, add it to the corresponding array. 

Additionally, a cave segment can choose to randomize itself on its own. Do this in OnBeginPlay

Note: keep the basic cave sections around, even if they are not spawned in the end. They are a good base for creating other cave sections. You do not need to inherit from them, but you DO need to inherit from BP_CaveParent. 

All cave sections need to be able to rotate THEMSELVES into place. There is a helper function in BP_CaveParent to assist with this. 

## Controlling the randomness

The first randomization happens with the selection of doors. This is handled in the Level Blueprint. 

The second round is the selection of a random cave of the given segment. (ie. which of the many X sections to create). Then the cave itself may choose to randomize itself. 

## Designing Caves

All of the caves (with limited exception) fit within a cubic space and have all exits in the same location. When adding features to the cave, this must remain consistent so that caves do not conflict with each other. 

### Item spawns

A cave section can allow spawning of items within it using spawn arrows. Create an arrow component with a tag of "item" and then call "Grab Item Arrows" in OnBeginPlay. This will populate the appropriate arrays that will be used by the item placer to populate the map with items. 