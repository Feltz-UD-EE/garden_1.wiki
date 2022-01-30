## Description

Periodically (every 10 or 15 minutes), the water level sensors in the rain barrels are read, and the results stored.

These are digital sensors, recording either presence or absence of water, and therefore each barrel may have multiple sensors in order to correctly control pumps and set alarms.

## Actors

* Software
* Water Level Sensors

## Prerequisites

* The sensors have been registered in the database and assigned to rain barrels.

## Steps

1. The Software energizes all the water level sensors
1. The Software directly reads a binary value for the presence of water from each sensor, and then stores it in the database.
1. The Software de-energizes all the water level sensors.

## Alternates

n/a

## Expected Result

1. A time-stamped entry will be present in the water_level_sensor_recordings table

## Notes
