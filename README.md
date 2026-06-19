# crx_police_dutylocations
FiveM duty locations script for LEO's & Government Agent's to use to go on or off duty! Third eye on a duty spot and toggle your duty status!
You may NOT resell or reupload this content as your own!
Or I will find you!!! >:(

# Dependencies
qb-core, es_extended, ox_target, & qb-target

# Steps on installing
* Drag and drop crx_police_dutylocations into your resource folder
* Add paste the following in your server.cfg
* ensure crx_police_dutylocations

# Configuration
```
Config = {}

-- Set your target system: 'ox' or 'qb'
Config.TargetSystem = 'ox' 

-- Set your notification system: 'ox' or 'qb'
Config.NotifySystem = 'qb' 

-- Duty Locations Configuration
Config.DutyLocations = {
    {
        name = "mission_row_duty",
        coords = vec3(446.57, -980.65, 30.71), -- Replace with your actual coordinates
        radius = 2.5,
        jobs = { ["police"] = true }, -- Only the 'police' job can use this spot
        label = "Go On/Off Duty",
        stationName = "Mission Row Police Station"
    },
    {
        name = "vinewood_police_duty",
        coords = vec3(629.9, -4.18, 82.78),
        radius = 2.5,
        jobs = { ["police"] = true }, 
        label = "Go On/Off Duty",
        stationName = "Vinewood Police Station"
    },
    {
        name = "vespucci_police_duty",
        coords = vec3(-1091.01, -816.7, 19.3),
        radius = 2.5,
        jobs = { ["police"] = true }, 
        label = "Go On/Off Duty",
        stationName = "Vespucci Police Station"
    },
    {
        name = "la_puerta_police_duty",
        coords = vec3(-469.53, -1061.01, 25.17),
        radius = 2.5,
        jobs = { ["police"] = true }, 
        label = "Go On/Off Duty",
        stationName = "La Puerta Police Station"
    },
    {
        name = "alta_police_duty",
        coords = vec3(250.1, -328.63, 45.55),
        radius = 2.5,
        jobs = { ["police"] = true }, 
        label = "Go On/Off Duty",
        stationName = "Alta Police Station"
    },
    {
        name = "alta_police_duty2",
        coords = vec3(254.03, -329.91, 45.55),
        radius = 2.5,
        jobs = { ["police"] = true }, 
        label = "Go On/Off Duty",
        stationName = "Alta Police Station"
    },
    {
        name = "davis_duty",
        coords = vec3(362.11, -1593.58, 29.29),
        radius = 2.5,
        jobs = { ["lssd"] = true, ["bcso"] = true }, -- Allows LSSD and BCSO
        label = "Go On/Off Duty",
        stationName = "Davis Sheriff Station"
    },
    {
        name = "la_mesa_duty",
        coords = vec3(836.99, -1288.63, 28.23),
        radius = 2.5,
        jobs = { ["sasp"] = true, ["sahp"] = true, ["sast"] = true }, -- State Trooper variants
        label = "Go On/Off Duty",
        stationName = "La Mesa Police Station"
    },
    {
        name = "la_mesa_duty2",
        coords = vec3(836.99, -1291.43, 28.23),
        radius = 2.5,
        jobs = { ["sasp"] = true, ["sahp"] = true, ["sast"] = true }, -- State Trooper variants
        label = "Go On/Off Duty",
        stationName = "La Mesa Police Station"
    },
    {
        name = "fib_duty",
        coords = vec3(117.01, -747.35, 45.75),
        radius = 2.5,
        jobs = { ["fib"] = true },
        label = "Go On/Off Duty",
        stationName = "FIB Headquarters"
    },
    {
        name = "fibpd_duty",
        coords = vec3(-584.87, -716.85, 36.39),
        radius = 2.5,
        jobs = { ["fib"] = true },
        label = "Go On/Off Duty",
        stationName = "FIB Police Station"
    },
    {
        name = "noose_duty",
        coords = vec3(2510.13, -429.29, 94.58),
        radius = 2.5,
        jobs = { ["noose"] = true },
        label = "Go On/Off Duty",
        stationName = "NOOSE Headquarters"
    },
    {
        name = "noose_duty2",
        coords = vec3(2504.42, -425.95, 94.58),
        radius = 2.5,
        jobs = { ["noose"] = true },
        label = "Go On/Off Duty",
        stationName = "NOOSE Headquarters"
    },
    {
        name = "noose_duty3",
        coords = vec3(2510.14, -357.12, 94.2),
        radius = 2.5,
        jobs = { ["noose"] = true },
        label = "Go On/Off Duty",
        stationName = "NOOSE Headquarters"
    },
    {
        name = "noose_duty4",
        coords = vec3(2505.39, -352.79, 94.2),
        radius = 2.5,
        jobs = { ["noose"] = true },
        label = "Go On/Off Duty",
        stationName = "NOOSE Headquarters"
    },
    {
        name = "pillbox_duty",
        coords = vec3(308.59, -596.47, 43.29),
        radius = 2.5,
        jobs = { ["ambulance"] = true },
        label = "Go On/Off Duty",
        stationName = "Pillbox Hill Hospital"
    },
    {
        name = "littleseoul_duty",
        coords = vec3(-926.99, -751.42, 18.05),
        radius = 2.5,
        jobs = { ["ambulance"] = true },
        label = "Go On/Off Duty",
        stationName = "Little Seoul Hospital"
    },
    {
        name = "davishospital_duty",
        coords = vec3(300.93, -1461.99, 29.97),
        radius = 2.5,
        jobs = { ["ambulance"] = true },
        label = "Go On/Off Duty",
        stationName = "Davis Medical Center"
    },
    {
        name = "davishospital_duty2",
        coords = vec3(292.02, -1455.2, 29.97),
        radius = 2.5,
        jobs = { ["ambulance"] = true },
        label = "Go On/Off Duty",
        stationName = "Davis Medical Center"
    },
    {
        name = "davishospital_duty3",
        coords = vec3(349.31, -1414.94, 32.43),
        radius = 2.5,
        jobs = { ["ambulance"] = true },
        label = "Go On/Off Duty",
        stationName = "Davis Medical Center"
    },
}
```

# How to use #
Go to a police station that you have set,
third eye the location
Go on or off duty!

* start the server
* ensure the resource has started in your console log

# Support
[Discord Server](https://discord.gg/6QchSKDY7j)
[Discord Server 2](https://discord.gg/YJXZagSzh7)
