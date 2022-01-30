## Description

Periodically (every 10 or 15 minutes), the soil moisture sensors are read, and the results stored.

The sensors are prone to corrosion, so they should only be powered on long enough to take a reading, and then shut off again.

## Actors

* Software
* Moisture Sensors

## Prerequisites

* The sensors have been registered in the database and assigned to zones.

## Steps

1. The Software energizes all the moisture sensors
1. The Software uses a multiplexer and A/D converter to acquire the resistive value (0-1023) for each sensor, and then store it in the database.
1. The Software de-energizes all the moisture sensors.

## Alternates

n/a

## Expected Result

1. A time-stamped entry will be present in the moisture_sensor_recordings table

## Notes

