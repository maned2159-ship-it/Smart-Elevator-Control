Smart Elevator Control

🧠 Core Entities & Relationships
1. Building
A system manages multiple buildings.
2. Floor
Each building has many floors.
3. Shaft
Each building has multiple shafts.
4. Elevator
Each shaft contains exactly one elevator.
5. RideRequest
Generated when a user presses a button on a floor.
6. Ride (Allocation)
A request gets assigned to an elevator.
7. ElevatorStatus
Tracks real-time state (idle, moving, maintenance, etc.).
8. MaintenanceRecord
Logs servicing and issues.
9. UsageLog
Historical trips for analytics.

🧱 Relational Schema (Tables)
Building
building_id (PK)
name
location


Floor
floor_id (PK)
building_id (FK)
floor_number
Shaft
shaft_id (PK)
building_id (FK)
shaft_number


Elevator
elevator_id (PK)
shaft_id (FK)
capacity
current_floor
status
RideRequest
request_id (PK)
floor_id (FK)
direction (UP/DOWN)
request_time


Ride
ride_id (PK)
request_id (FK)
elevator_id (FK)
source_floor
destination_floor
start_time
end_time
status

ElevatorStatus
status_id (PK)
elevator_id (FK)
current_floor
direction
load
timestamp

MaintenanceRecord
maintenance_id (PK)
elevator_id (FK)
issue
status
start_date
end_date

UsageLog
log_id (PK)
elevator_id (FK)
ride_id (FK)
passengers_count
trip_duration
timestamp

   
