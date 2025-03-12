To make ship structures spawn into the world and start moving you need to make sure of a couple of things:
- the .nbt file is in the pirates/flyingship or pirates/ship directory, this is so it spawns as a ship rather than a structure
- the motion invoking block is placed at around 0 world time, this is so it updates its instructions
