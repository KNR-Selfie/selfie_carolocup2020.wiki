

# List of actions and Messages
All of them are contained in [this](https://github.com/KNR-Selfie/selfie_carolocup2020/tree/master/src/selfie_msgs) folder
## Actions
List of enums used in action_status is [here](https://github.com/KNR-Selfie/selfie_carolocup2020/wiki/action_status-enums)

 - [park.action](https://github.com/KNR-Selfie/selfie_carolocup2020/blob/master/src/selfie_msgs/action/park.action) - used to park in earlier detected spot 
used in nodes:

|  |values|additional description|
|--|--|--|
|goal|geometry_msgs/Polygon parking_spot|minimal length of parking spot|
||bool park|
|result |bool done||
|feedback|float32 distance ||
||uint32 action_status|one of enums describing state|
 - [search.action](https://github.com/KNR-Selfie/selfie_carolocup2020/blob/master/src/selfie_msgs/action/search.action)
 used to detect free places  and navigate in parking zone
used in nodes: 'detect_parking_spot'

|  |values|additional description|
|--|--|--|
|goal|float32 min_spot_lenght|minimal length of parking spot|
|result |geometry_msgs/Polygon parking_spot|4 points describing location of found spot|
|feedback|uint32 action_status|one of enums describing state|

- [starting.action](https://github.com/KNR-Selfie/selfie_carolocup2020/blob/master/src/selfie_msgs/action/starting.action)

|  |values|additional description|
|--|--|--|
|goal|float32 distance|distance to cover|
|result |uint32 drive_mode|according to pressed button choose current mode|
|feedback|uint32 action_status|one of enums describing state|

- [driving.action](https://github.com/KNR-Selfie/selfie_carolocup2020/blob/master/src/selfie_msgs/action/driving.action)

|  |values|additional description|
|--|--|--|
|goal|bool mode|0 - parking scenario, 1 - obstacles scenario|
|result | bool parking_area|parking area flag|
|feedback|uint32 action_status|one of enums describing state|

## Messages
- [PolygonArray](https://github.com/KNR-Selfie/selfie_carolocup2020/blob/master/src/selfie_msgs/msg/PolygonArray.msg)

|type|name|
|--|--|
|geometry_msgs/Polygon[]|polygons|
- [RoadMarkings](https://github.com/KNR-Selfie/selfie_carolocup2020/blob/master/src/selfie_msgs/msg/RoadMarkings.msg) -Polynomial coefficients for fitted lines, starting from the constant term


|type|name|
|--|--|
|float32[]|left_line|
|float32[]|center_line|
|float32[]|right_line|
- [ParkingInfo](https://github.com/KNR-Selfie/selfie_carolocup2020/blob/master/src/selfie_msgs/msg/ParkingInfo.msg)
