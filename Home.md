# Welcome to the Traccar Scope Wiki

## Application help

Start with [Getting started](Getting-Started), then use the illustrated walkthroughs:

For a clean first-test installation of both applications with one script, see [Automated Traccar + Traccar Scope installation](Install-Traccar-and-Traccar-Scope).

For application connection settings and deployment names, see [Traccar Scope API](Traccar-Scope-API).

- [Mobile guide: Map, Devices, Trips, and More](Mobile-Guide)
- [Map and vehicle status](Map-and-Vehicle-Status)
- [Inspect a route point and vehicle status](Map-Point-Telemetry)
- [Trips, days, tags, and notes](History-and-Trips)
- [Telemetry graphs](Telemetry-Graphs)
- [Reports](Reports)
- [Settings and vehicle setup](Settings-and-Vehicle-Setup)
- [Vehicle Catalog and assignments](Vehicle-Catalog)
- [Named Places and track markers](Named-Places-and-Track-Markers)
- [Trip Tags](Trip-Tags)
- [Device Protocol Profile Editor](Device-Protocol-Profile-Editor)
- [Import and export](Import-and-Export)
- [Troubleshooting](Troubleshooting)

The current interface combines History and trip content into one **Trips** panel, with months containing days and each day containing its trips. **Select** combines whole days and individual trips for graphing. On phones, **Map**, **Devices**, **Trips**, and **More** replace the floating-window workflow.

Use your own installation's application URL when following these instructions. Screenshots show the working application with sensitive values cropped out, covered, or blurred. The highway example omits private endpoints and covers numeric coordinates. Keys and credentials are covered permanently; VINs and stored tag names are blurred.

If you used Automatic and moved to Bouncie, this project is built for that exact path.

I have tracked my vehicles since 2015. After Automatic shut down, Bouncie covered core tracking, but I still wanted features and historical control that were missing for my workflow.

Running Traccar in Docker with a Teltonika FMB003 removed monthly tracking costs and gave me full telemetry ownership. Traccar Scope grew from that setup into a practical, self-hosted system for trip history, analysis, and diagnostics.

### What this project does
* Imports Bouncie trip and point history into its own database for long-term use.
* Supports Traccar-based telemetry and trip analysis workflows.
* Keeps imports provider-friendly with rate-limited backfill processing.
* Graph ODB2 Telemetry over trips or days.
* Share Graphs with others in a variety of ways. Your mechanic or friends.
* Includes features for racers of all types. Start/Finish lines, split marks can all be tracked and exported for complete review. Track 
* Provides datapoints along routes that include ODB2 information.
* Basic user and group administration screens. Give access to a vehicle, or a tracker device.
* Many reports with fully downloadable data.
* All data is configured to be exportable in different fashions to work in other apps.


### Important expectation
Large Bouncie history imports are intentionally paced to avoid overloading provider systems. Importing a full year can take time, but it is designed to be safe and repeatable.

## Start Here
Project overview: (https://github.com/Danvanf/Traccar-Scope#readme)

Settings and screenshots guide: (https://github.com/Danvanf/Traccar-Scope/blob/master/docs/SETTINGS_CONFIGURATION_GUIDE.md)

Architecture and operations notes: (https://github.com/Danvanf/Traccar-Scope/blob/master/AI_OVERVIEW.md)
