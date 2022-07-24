Welcome to the garden_1 wiki!

# Purpose
* Automate watering of my garden, using a drip irrigation system fed from rain barrels, with sensors that are tuned to the type of plant being grown.

# MVP
* Hardware: A single Raspberry Pi, with multiple water sensors and solenoid vales, along with a pump for pressurizing the drip irrigation lines.  Power supplied by 12V gel cell battery.
* Software Stack: Ruby on Rails with Sqlite database, with a public page and secure login.  A few small Python files for hardware control.
* Communications: Relies on my local WiFi connection point.
* Scope: Currently running 10 zones, with each zone corresponding to 1 kind of plant (or multiple very similar plants, such as spinach and lettuce).

# Future Development
Pull requests are welcome.  The author has identified a number of improvements, including additional sensor types, backup water sources, and many UI improvements.

See [Future Enhancements](https://github.com/Feltz-UD-EE/garden_1/wiki/Future-Enhancements) for details.

# Overview

* [Hardware Stack](https://github.com/Feltz-UD-EE/garden_1/wiki/Hardware-Stack)
* [Software Stack](https://github.com/Feltz-UD-EE/garden_1/wiki/Software-Stack)

# Use Cases

[Overview](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Cases)
1. [Look at overall status (any user)](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-1:-Look-at-overall-status-(any-user))
1. [Look at details (logged in user)](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-2:-Look-at-details-(logged-in-user))
1. [Login](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-3:-Login)
1. [Logout](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-4:-Logout)
1. [Record current moisture levels](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-5:-Record-current-moisture-levels)
1. [Irrigate a zone](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-6:-Irrigate-a-zone)
1. [CRUD a tank](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-7:-CRUD-a-tank)
1. [CRUD a zone](https://github.com/Feltz-UD-EE/garden_1/wiki/Use-Case-8:-CRUD-a-zone)

# Inspirations, Credit, and Resources

Thanks to Kousheek Chakraborty and Satya Schiavina for their post at [instructables.com/Raspberry-Pi-Powered-IOT-Garden](https://www.instructables.com/Raspberry-Pi-Powered-IOT-Garden/) which inspired me to start this project.

