# Context

# Actors

**Software**: the software-only portion of the overall system, running on Raspberry Pi hardware, including a SQLite database.

**Sensors**: various analog or digital sensors (3.3VDC or 5.0VDC) for measuring data such as soil moisture, air or soil temperature, humidity, sunlight, and water levels in rain barrels.

**Pumps**: 12VDC water pumps for transferring water from one barrel to another, or for feeding drip irrigation lines via the valves.

**Valves**: 12VDC solenoid valves for actuating water flow into drip irrigation lines.

**User**: The user of the system, who may or may not have access rights for making configuration changes and reviewing past data.

Pumps and valves are referred to collectively as "actuators".

Sensors and actuators are controlled using the GPIO pinouts on the Raspberry Pi, along with a variety of ICs for A/D conversion and multiplexing.  Power control for actuators is accomplished with relays and flip-flops.

# List of Use Cases

1. [Look at overall status (any user)](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-1:-Look-at-overall-status-(any-user))
1. [Look at details (logged in user)](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-2:-Look-at-details-(logged-in-user))
1. [Login](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-3:-Login)
1. [Logout](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-4:-Logout)
1. [Record current moisture levels](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-5:-Record-current-moisture-levels)
1. [Irrigate a zone](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-6:-Irrigate-a-zone)
1. [CRUD a tank](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-7:-CRUD-a-tank)
1. [CRUD a zone](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-8:-CRUD-a-zone)
