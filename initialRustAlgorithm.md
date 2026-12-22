## Hayate-2D initial algorithm
+ ecs tracks name of sprite, position, and rotation, and doesn't have to store beziers
+ hayate tracks name of sprite, position, and rotation, and a list of all beziers
using one cpu core:
load in any new sprites from the ecs
for each sprite position update:
    get list of tiles(in one layer) sprite occupies
    write a position update for sprite name in each relevant tile's update table
for each tile:
    for each layer:
        for each update:
            for each bezier:
                assume max bezier size (40x40)
                if bezier position means it should be moved to another table:
                    
                    
    

