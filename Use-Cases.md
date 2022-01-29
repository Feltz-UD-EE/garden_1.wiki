# Context

# Actors

**Software**: the software-only portion of the overall system, running on Raspberry Pi hardware, including a SQLite database.

**Sensors**: various analog or digital sensors (3.3VDC or 5.0VDC) for measuring data such as soil moisture, air or soil temperature, humidity, sunlight, and water levels in rain barrels.

**Pumps**: 12VDC water pumps for transferring water from one barrel to another, or for feeding drip irrigation lines via the valves.

**Valves**: 12VDC solenoid valves for actuating water flow into drip irrigation lines.

**Operator**: The user of the system, with access rights for making configuration changes and reviewing past data.

**Public**: Any member of the public with read-only access to status and summary data.

Pumps and valves are referred to collectively as "actuators".

Sensors and actuators are controlled using the GPIO pinouts on the Raspberry Pi, along with a variety of ICs for A/D conversion and multiplexing.  Power control for actuators is accomplished with relays and flip-flops.

# List of Use Cases

1. Soil moisture level is read periodically
1. Rain barrel level is read periodically
1. Other sensor measurements are read periodically
1. Start irrigating a zone
1. Stop irrigating a zone
1. Transfer water from one barrel to another
1. Change desired moisture level for a zone
1. View current status
1. Review sensor recordings and actuator performance
