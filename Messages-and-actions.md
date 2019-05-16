
# List of actions and Messages

## Actions

 - `park.action` - used to park in earlier detected spot

|  |values|additional description|
|--|--|--|
|goal|
|result |
|feedback|
 - `parking.action`

|  |values|additional description|
|--|--|--|
|goal|geometry_msgs/Polygon parking_spot|4 points describing location of found spot|
||bool park|?|
|result |bool done|
|feedback|float32 distance|
 - `search.action` - used to detect free places

|  |values|additional description|
|--|--|--|
|goal|float32 min_spot_lenght|minimal length of parking spot|
|result |geometry_msgs/Polygon parking_spot|4 points describing location of found spot|
|feedback|float32 distance_to_first_place<br>string info||



## Messages