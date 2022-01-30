## Description

Periodically (every 10 or 15 minutes), other sensors (humidity, temperature, sunlight) are accessed, and the results stored.

The exact type and number of these sensors is still TBD.  They will not have an effect on the logic of drip irrigation, but will be other useful data for retrospective analysis of the garden.

## Actors

* Software
* Other Sensors

## Prerequisites

* The sensors have been registered in the database and assigned to zones.

## Steps

1. The Software energizes all the other sensors.
1. The Software, using an A/D converter, reads a value from each sensor and then stores it in the database.
1. The Software de-energizes all the other sensors.

## Alternates

n/a

## Expected Result

1. A time-stamped entry will be present in the <foobar>_sensor_recordings table

## Notes
