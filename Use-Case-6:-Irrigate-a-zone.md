## Description

After soil moisture readings are taken, the system decides which zones (if any) should be irrigated, and activates the appropriate tanks and valves.

## Actors

* Software
* Pumps
* Valves

## Prerequisites

* Valve pin is set up correctly for each zone.
* Pump pin is set up correctly for each tank.
* Pinouts and wiring match the DB entries.
* Valves and pumps are physically attached.
* Use Case 5 has been run.

## Steps

1. The Software compares the moisture threshold for each zone to the most recent moisture reading.
1. Any zone which requires water has its valve energized.
1. Any tank which has 1 or more zones that require water has its pump energized.

## Alternates

If a zone is not planted, it is not irrigated.

## Expected Result

1. Water flows to the appropriate zones.

## Notes

