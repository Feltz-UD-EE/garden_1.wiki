# Context

# Actors

Software: the software-only portion of the overall system, running on Raspberry Pi hardware, including a SQLite database.
Sensors: various analog or digital sensors (3.3VDC or 5.0VDC) for measuring data such as soil moisture, air or soil temperature, humidity, sunlight, and water levels in rain barrels.
Pumps: 12VDC water pumps for transferring water from one barrel to another, or for feeding drip irrigation lines via the valves.
Valves: 12VDC solenoid valves for actuating water flow into drip irrigation lines.
Operator: The user of the system, with access rights for making configuration changes and reviewing past data.
Public: Any member of the public with read-only access to status and summary data.

Sensors, pumps, and valves are controlled using the GPIO pinouts on the Raspberry Pi, along with a variety of ICs for A/D conversion and multiplexing, plus relays and flip-flops for turning on and off individual 12VDC lines.

# List of Use Cases

