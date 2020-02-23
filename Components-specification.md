## Why do we need a separate specification as a wiki page

* Because it's easier to read on a phone
* Because it's not worth it to setup the whole doc-generation stuff just for this specification
* To keep the thing safe from git-related fuckups


## The idea
This document is meant to define the nessesary interfaces that each team will implement. While the internal details are left for the teams, all members must be aware of the public APIs and know how they behave, in order to build a interconnected architecture of components.

# Nav module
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

#

`hold()`

Holds the plane in place until continue_flight() is called. The rules expect the plane to be able to hold in place when ordered. During hold, the plane shall circle around its current position.

#

`continue_flight()`

Continues the flight from the hold() state.

#

`land(lat, lon)`

Lands the plane at the given coordinates.

#

`set_flight_route(route)`

Sets the route for the plane to follow. Route is defined as a set of points `(lon, lat, height=some_sane_default)`. The plane starts to follow the route immediately after this function call. After the last route point is reached, plane starts to circle around it.

# ML module

Controls the YoloML-based scanner that locates the shed and determines an optimal landing zone.


### **`Fields`**

`shed_image`: *to be determined*

`shed_lon`: *float*

`shed_lat`: *float*

`landing_zone_lon`: *float*

`landing_zone_lat`: *float*

`shed_found`: *boolean*

`shed_found_likelyness`: *float*

### **`Methods`**





