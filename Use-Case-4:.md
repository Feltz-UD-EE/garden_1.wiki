## Description

Immediately after soil moisture sensors are read, the software determines if a zone is below its specified moisture threshold.  If so, the appropriate valve is opened and the appropriate water pump is turned on to distribute water to that zone.

## Actors

* Software
* Pumps
* Valves

## Prerequisites

* The valves have been registered in the database and assigned to zones.
* The pumps have been registered in the database, and assigned to rain barrels.
* The zones have been assigned to a pump.

## Steps

1. The Software compares the most recent entry in the moisture_sensor_recordings table for each zone to the moisture_threshold setting for that zone.
1. If a zone is below its threshold, the Software opens the valve for that zone and turns on the pump feeding that zone.

## Alternates

In Step 2, if the zone is above its moisture threshold, then nothing happens for that valve.  The pump can, of course, be activated because it is needed to feed another zone (pumps feed 8-10 zones).

## Expected Result

1. Water will flow to any zone that is below its moisture threshold.

## Notes

