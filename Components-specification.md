## Why do we need a separate specification as a wiki page

* Because it's easier to read on a phone
* Because it's not worth it to setup the whole doc-generation stuff just for this specification
* To keep the thing safe from git-related fuckups


## The idea
This document is meant to define the nessesary interfaces that each team will implement. While the internal details are left for the teams, all members must be aware of the public APIs and know how they behave, in order to build a interconnected architecture of components.

# UavNav
Communicates with the plane's onboard computer. All things connnected with the plane's navigation system. A wrapper around PyMavlink, which also takes care of respecting UAV Challenge flight rules and lets other system components access the plane's data.

**Write a SITL-only version for now.**


### **`Fields`**

`armed`: *boolean*

`lat`: *float*

`lon`: *float*

`altitude`: *float*

`route`: *to be determined*

`current_route_point`: *int*

### **`Methods`**

#

`takeoff()`

Arms the plane and takes off.

# 

`fly_to_point(lat, lon, alt)`

Used for manual controls. After the target point is reached, the plane will circle around it.
