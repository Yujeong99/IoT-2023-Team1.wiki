# 1. Brief Description of the Project
The project aims to create a service that enables indoor location tracking within the Gachon University AI Engineering Building(4th and 5th floors), using Android devices. Additionally, it will provide navigation guidance to users, helping them navigate to their desired destinations within the building.

# 2. System architecture
+ Location tracking using WIFI-RTT, referring to the "Connectivity samples" available on GitHub. This resource will guide me on utilizing WIFI-RTT for accurate indoor positioning and tracking.
+ Also, we planed to utilize the K-Nearest Neighbors (KNN) algorithm.
+ We will utilize the built-in barometer sensor on smartphones, and the gyroscope sensor to determine the orientation or direction.
+ In the admin mode, indoor positioning will be performed, and data such as SSID, RTT, RSSI, location names, destination or waypoints will be stored.
+ Based on this data, distances and routes will be calculated to provide users in the user mode with the ability to track their own location and receive navigation services.

# 3. Destination, Waypoints, and Routes
We randomly selected 5 destinations and set corridors and stairs as waypoints.
We will use the Dijkstra algorithm to find the shortest path and measure the distance.