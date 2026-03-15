# RCOMP 2025-2026 Project 1 - Sprint 1 - Member 1240941
===========================================
(This folder is to be created/edited by the team member 1240941 only)

# Dimensions of the rooms
## Level 1 (Departures)
| Room  | Dimensions | Area  | Outlets ((Area*2)/10) |
|-------|------------|-------|-----------------------|
| 2     | 14 x 20    | 280   | 56                    | 
| 4     | 14 x 20    | 280   | 56                    |
| 5     | 20 x 14    | 280   | 56                    |
| 7     | 14 x 20    | 280   | 56                    |
| 8     | 14 x 14    | 196   | 40                    |
| 9     | 14 x 17    | 238   | 48                    | 
| 10    | 14 x 25    | 350   | 70                    |
| 12    | 14 x 30    | 420   | 84                    |
| 13    | 33 x 13    | 429   | 86                    | 
| 14    | 22 x 13    | 286   | 58                    |
| Total | ---------  | 3039  | 610                   |

## Level 2 (Arrivals)
| Room   | Dimensions | Area | Outlets ((Area*2)/10) |
|--------|------------|------|-----------------------|
| 2      | 13 x 25    | 325  | 65                    | 
| 3      | 42 x 14    | 588  | 118                   | 
| 4      | 13 x 25    | 325  | 65                    |
| 7      | 28 x 14    | 392  | 79                    |
| 10     | 43 x 14    | 602  | 121                   |
| 11     | 15 x 22    | 330  | 66                    |
| 12     | 15 x 10    | 150  | 30                    |
| 14     | 33 x 14    | 462  | 93                    |
| 15     | 39 x 14    | 546  | 110                   |
| 16     | 27 x 14    | 378  | 76                    |
| 17     | 23 x 14    | 322  | 65                    |
| 18     | 33 x 14    | 462  | 93                    |
| 19     | 23 x 14    | 322  | 65                    |
| Total  | ---------  | 5204 | 1046                  |

# Task 1 - Room area measurement and network outlets estimation
**Building:** Terminal 3 (T3)  
**Dimensions:** 200x200 meters (40,000 m² per floor)  
**Floors:** Level 1 (Departures) and Level 2 (Arrivals)

## Level 1 Estimation:
* **Perimeter Outlets (Left & Upper walls):** (200m-11,5m) (Left) -> 188,5/5 = **38 outlets** | (200m - 8,57m) (Upper) -> 191,4/5 = **39 outlets**
* **Total Perimeter Outlets:** 77 outlets
* **Outlets calculation (2 per 10 m²):** Sum of outlets of every room = **610 outlets**
* **Total: 687 outlets**

## Level 2 Estimation:
* **Outlets calculation (2 per 10 m²):** Sum of outlets of every room = **1046 outlets**
### Total for Terminal 3: 1733 outlets

# Task 2 - Pinpointing outlet positions over the provided floor plans
After the quantitative calculation of the number of outlets (Task 1), they were strategically positioned on the provided floor plans. The distribution followed a common-sense logic to ensure total and efficient coverage:
* **Perimeter Zones:** Outlets were placed along the **External Left Wall** and **External Upper Wall** (as per T3 specifications), with a strict spacing of 5 meters between each point.
* **Standard Rooms:** The outlets were distributed symmetrically and uniformly along the perimeter of the room walls.
* **Wireless Access Points (APs):** Outlets for APs were not overlooked. They were planned to be installed in the dropped ceiling (at a height of 4 meters), distributed in a geometric grid layout to ensure total wireless coverage without dead zones, fulfilling the planned ratio of 1 AP for every 50 meters of diameter.

# Task 3 - Cross-Connect locations (IC and HC)
* **Intermediate Cross-Connect (IC):** Located on **Level 1, Room 15**. This room was selected due to its proximity to the external underground technical ditch (only 10 meters away) and the presence of two vertical cable passageways, which optimizes the connection to the ***Campus Backbone***.
* **Horizontal Cross-Connects (HCs) - Level 1:** 3 HCs installed in technical rooms (Rooms 1, 11, and 15). The HC in Room 15 shares the rack with the IC.
* **Horizontal Cross-Connects (HCs) - Level 2:** 3 HCs installed in the corresponding technical rooms (Rooms 1, 13, and 20), vertically aligned with the lower floor to facilitate backbone pathways.

# Task 4 & 5 - Pathways and Cable Types
The project combines raceways and vertical pathways for Backbone routing, using OS2 Single-mode Optical Fiber to interconnect technical rooms. The horizontal distribution flows through dropped ceilings to users and Access Points.

* **CAT7 Copper Cable:** Chosen as the minimum project requirement to ensure high-speed connections for final links under 90 meters, providing security against airport electromagnetic interference.
* **Optical Fiber (Backbone):** Enforced for the Backbone because it surpasses copper distance limits and offers massive bandwidth to interconnect the terminal's technical rooms and the connection to Terminal 2 (MC).

# Inventory
| Item                | Quantity  |
|---------------------|-----------|
| CP                  | 44        |
| Outlets             | 1883      |
| Access Points       | 150       |
| Cooper Cable        | ~115000 m |
| Fiber Optical Cable | ~2200 m   |
