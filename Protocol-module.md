
# Protocol module

Unified telemetry and remote control over the mission vehicles.


### **`Protocol frame - remote control orders`**
Data that will be sent from ground control station to the vehicles. Pre-alpha version, only for planes control, constant packet length, UDP protocol. Refer to [python's struct library documentation](https://docs.python.org/3/library/struct.html) for the info on how to pack the data into a byte array.

```
vehicle_id: char
action_id: char
action_lat: float
action_lon: float
```

### **`Protocol frame - telemetry data`**
All planes shall regularly send their telemetry data to the ground station. Once again, pre-alpha telemetry packet concept, also using [struct](https://docs.python.org/3/library/struct.html).

```
vehicle_id: char
action_id: char
current_lat: float
current_lon: float
```



### **`Functions`**

#

`encode(data)`

Create a telemetry packet.


#

`decode(packet)`

Parse the order received through UavComs (described below) and return the parsed data.
