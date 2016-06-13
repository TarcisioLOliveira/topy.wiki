Before you do anything else, please just read through the list of 
[Keywords on the Help page](https://github.com/williamhunter/topy/wiki/Help). Else the below is going to make very little sense.

# 2D problems
## Tutorial 1
_NOTE:- This is a work in progress, check back again soon, I should have it finished in the next two weeks or so._

### Problem
Two loads acting on a 30x30 square area, supported at two locations at the bottom. What is the stiffest structure I can place inside the area to resist the two loads?
https://cloud.githubusercontent.com/assets/14232913/16013985/b32be4ca-318f-11e6-9b68-f684d7371a00.png
Note that the bottom left constraint can 'slide' in the horizontal direction (along the X-axis).

### Approach
We start with a 30x30 grid, with loading (forces at nodes) and constraints (fixtures at nodes) as shown in the figure above (the magenta arrows are the loads). Note that the node numbering is from top left corner downwards - ALL 2d ToPy problems must follow this numbering scheme. (The mesh was created using proprietary FEA software, just to aid in visibility, doing the same on graphing paper is possible, but not as easy. I explain a little bit further down how you can use spreadsheet software to accomplish the same, with a bit more effort.)

### Trivial solution
The stiffest possible structure we can place in our 30x30 domain (region/area) is simply to put material everywhere in the domain, but that's **exactly what we don't want to do**.

### Solution for limited material usage
Assume we don't have material to fill the 30x30 area, let's say we only have 20x20 (400) elements that we need to place in the 900 possible locations in our grid, but where to place them to obtain an optimally stiff structure? The solution to this problem is topology optimisation.

To be continued...