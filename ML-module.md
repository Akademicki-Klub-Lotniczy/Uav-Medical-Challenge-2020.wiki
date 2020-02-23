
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

#

`scan_step(plane: UavNav)`

Take a picture, process it and try to locate the shed and a landing zone. If the likelyness (probability of successfull shed detection) is higher than *SOME_VALUE_WE_WILL_DETERMINE_EXPERIMENTALLY*, replace the shed-related data fields with the new data.

