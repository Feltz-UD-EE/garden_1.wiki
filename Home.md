Welcome to the garden_1 wiki!

# Purpose
* Automate watering of my garden, using a drip irrigation system fed from rain barrels, with sensors that are tuned to the type of plant being grown.
* Record other useful data, including temperature.

# MVP
* Hardware: A single Raspberry Pi, with multiple water sensors and solenoid vales, along with a pump for pressurizing the drip irrigation lines.  Power supplied by 12V gel cell battery.
* Software Stack: Ruby on Rails with Sqlite database, running headless, with a public page and secure login.
* Communications: Relies on my local WiFi connection point.
* Scope: Up to 10 zones, with each zone corresponding to 1 kind of plant (or multiple very similar plants, such as spinach and lettuce).

# Future Development
* Multiplexing to allow control of 16+ zones.
* Multiple water sources.
* Additional sensor types such as sunlight, temperature, humidity, and water level in rain barrels.
* Water transfer from reserve rain barrel(s).
* Automated SMS alerts for faults, empty rain barrels, etc.

# Use Cases
* Look at overall status (any user)
* Look at details (logged in user)
* Login
* Logout
* Record current moisture level
* Irrigate a zone
* CRUD a tank
* CRUD a zone

# Inspirations, Credit, and Resources

