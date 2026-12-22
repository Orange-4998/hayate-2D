## Hayate-2D initial algorithm
+ ecs tracks name of sprite, position, and rotation, and doesn't have to store beziers
+ hayate tracks name of sprite, position, and a list of all beziers
+ beziers are stored as 8x6=48 bits plus 13-bit sprite ID plus 1-bit transfer enable plus 2-bit transfer location
using one cpu core:
load in any new sprites from the ecs into relevant tiles
for each sprite position update:
    get list of tiles(in one layer) sprite occupies
    write a position update for sprite name in each relevant tile's update table
for each tile:
    for each layer:
        for each update:
            for each bezier:
                if transfer enable is 1 remove bezier
                assume max bezier size (40x40)
                if bezier position means it should be moved to another table:
                    set transfer enable to 1
                    set relevant transfer location
                otherwise:
                    


                    
                    
                    
    

