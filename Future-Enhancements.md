Pull requests are welcome.  Following is the list of future enhancements that the author has identified, broken down by category.

## Sensors

* temperature: soil and/or air.
* sunlight
* air humidity
* tank water level

## Water Sources

* backup sources, like daisy-chained water barrels; this would require sensors in each tank

## UX

* Better navigation
* Overall site CSS
* Responsive mobile design
* Better visual representation of zones and tank/valve status
* Graphs of moisture levels over time
* Refactor moisture level a more intuitive 1-100 scale, hiding the inverted 0-1023 from the user

## Alerts

* SMS or email notification of anomalies, such as dry water tanks or zones that are consistently dry (which may indicate a hardware failure).

## Scaling

* Use multiplexers & flip-flops to handle a large number of valves and tanks with only a few RaspberryPi BCM output pins.
