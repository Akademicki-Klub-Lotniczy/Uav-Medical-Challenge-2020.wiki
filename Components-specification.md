## Why do we need a separate specification as a wiki page

* Because it's easier to read on a phone
* Because it's not worth it to setup the whole doc-generation stuff just for this specification
* To keep the thing safe from git-related fuckups


## The idea
This document is meant to define the nessesary interfaces that each team will implement. While the internal details are left for the teams, all members must be aware of the public APIs and know how they behave, in order to build a interconnected architecture of components.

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





