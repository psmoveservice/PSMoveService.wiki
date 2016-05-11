# Outline

The PSMove sphere relative position can be determined using one of several different techniques. This Wiki page describes some of those techniques.

1. [Common Steps](Optical-Tracker-Algorithms#common-steps)
1. [Analytic solution after ellipse fitting](Optical-Tracker-Algorithms#analytic-solution-after-ellipse-fitting)
1. [Cone fitting](Optical-Tracker-Algorithms#cone-fitting)
1. [2 or more cameras with overlapping frustums](Optical-Tracker-Algorithms#2-or-more-cameras-with-overlapping-frustums)
1. [Other Information](Optical-Tracker-Algorithms#other-information)

# Common Steps

# Analytic solution after ellipse fitting

This is the algorithm I used in [my fork](https://github.com/cboulay/psmoveapi) of [psmoveapi](https://github.com/thp/psmoveapi). The sphere can be thought of as a base of a cone whose vertex is at the camera focal point. The camera's sensor plane can be thought of as a slice through the cone, creating an ellipse. We fit an ellipse to the blob. Then we can determine the sphere's 3D position by using similar triangles to relate known quantities (camera FOV, focal length, ellipse centre, major and minor axes) to unknown quantities. The image below presents the variables then the code below that outlines how to solve for unknown variables.

![Tracker Algorithm - Position from ellipse](https://raw.githubusercontent.com/cboulay/psmove-ue4/master/wiki_pics/MoveTracker.png)
TODO: Update [image link](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/MoveTracker.png) after PSMoveService goes public.


# Cone fitting

# 2 or more cameras with overlapping frustums

# Other Information

TODO: Links to sensor fusion