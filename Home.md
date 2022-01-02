Welcome to the garden_1 wiki!

# Purpose
* Automate watering of my garden, using a drip irrigation system fed from rain barrels, with sensors that are tuned to the type of plant being grown.
* Record other useful data, including temperature.

# MVP
* Hardware: A single Raspberry Pi, with multiple water sensors and solenoid vales, along with pumps for transferring water and maintaining pressure.  Power supplied by 12V gel cell battery.
* Software Stack: Ruby on Rails with Sqlite database, running headless, with a public page and secure login.
* Communications: Relies on my local WiFi connection point.
* Scope: Up to 8 zones, with each zone corresponding to 1 kind of plant (or multiple very similar plants, such as spinach and lettuce).

# Future Development
* Multiple hardware sets, or multiplexing, to allow control of 16+ zones.
* Additional sensor types such as sunlight and humidity.
* Automated SMS alerts for faults, empty rain barrels, etc.
* Cloud database storage.

# Use Cases
* Sensors are activated every 15 minutes and current state is recorded.
* Start irrigating a zone.
* Stop irrigating a zone.
* Transfer water from one barrel to another.
* Change desired moisture level for a zone.
* Review recordings.

# Inspirations, Credit, and Resources

