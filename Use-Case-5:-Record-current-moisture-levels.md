## Description

Periodically (every 10 or 15 minutes), the soil moisture sensors are activated and read, and the results stored.

The sensors are prone to corrosion, so they should only be powered on long enough to take a reading, and then shut off again.

## Actors

* Software
* Moisture Sensors

## Prerequisites

* Sensor pin/index is set up correctly for each zone.
* Pinouts and wiring match the DB entries.
* Moisture sensors are physically attached and embedded in the soil.

## Steps

1. The Software energizes all the moisture sensors.
1. The Software uses a multiplexing A/D converter to acquire the resistive value (0-1023) for each sensor, and then stores it in the database.
1. The Software de-energizes all the moisture sensors.

## Alternates

If a zone is not planted, its sensor is skipped.

## Expected Result

1. A time-stamped entry will be present in the moisture_recordings table for each sensor.

## Notes

