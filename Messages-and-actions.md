
# List of actions and Messages
All of them are contained in [this](https://github.com/KNR-Selfie/selfie_carolocup2020/tree/master/src/selfie_msgs) folder
## Actions

 - `park.action` - used to park in earlier detected spot 
used in nodes:

|  |values|additional description|
|--|--|--|
|goal|
|result |
|feedback|
 - `parking.action`
used in nodes:

|  |values|additional description|
|--|--|--|
|goal|geometry_msgs/Polygon parking_spot|4 points describing location of found spot|
||bool park|?|
|result |bool done|
|feedback|float32 distance|
 - `search.action` - used to detect free places  
used in nodes: 'detect_parking_spot'

|  |values|additional description|
|--|--|--|
|goal|float32 min_spot_lenght|minimal length of parking spot|
|result |geometry_msgs/Polygon parking_spot|4 points describing location of found spot|
|feedback|float32 distance_to_first_place<br>string info||



## Messages
- 'PolygonArray'

|type|name|
|--|--|
|geometry_msgs/Polygon[]|polygons|
- 'RoadMarkings' -Polynomial coefficients for fitted lines, starting from the constant term


|type|name|
|--|--|
|float32[]|left_line|
|float32[]|center_line|
|float32[]|right_line|
- 'ParkingInfo' 
