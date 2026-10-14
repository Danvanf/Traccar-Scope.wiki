# Map and vehicle status

The main screen combines the map with movable panels for history, trips, notifications, and vehicle status. Open **Devices** to choose which trackers are included.

## Map controls

Use **+** and **−** to zoom. The toolbar below them contains these controls, from top to bottom:

| Control | Purpose |
| --- | --- |
| Named places pin | Show or hide named places on the map. |
| Fit arrows | Resume automatic zoom and fit the visible map data. |
| Settings gear | Open application settings. |
| Import/export arrow | Open data export and CSV restore tools. |
| Reset windows arrow | Return floating panels to their original positions. |

![Map toolbar, cropped to the controls](https://raw.githubusercontent.com/wiki/Danvanf/Traccar-React/images/01-map-controls.jpg)

The **Speed bands** legend explains the colors used for speed ranges. Double-click the legend to reach its editor. **Track locations** identifies the start and finish colors.

## Read vehicle status

The **Vehicle Status** card shows values associated with the point being displayed, such as ignition, supply voltage, satellite count, and motion. Check the point timestamp and age before interpreting the values as current. Selecting a historical trip can show a historical point.

Use the **−** button to collapse the card. Expand **Other fields** to inspect the displayed attribute JSON; it may include fields also represented in the main card. The adjacent copy button copies that attribute data to the clipboard.

Fields depend on the tracker, available data, assigned protocol profile, and vehicle field preferences. A missing RPM or temperature value does not by itself prove a vehicle fault.

## Arrange the workspace

Drag a panel by its heading or drag area to reposition it. Drag the resize handle on History, Notifications, or Trips to change its height. Use **Reset windows to original positions** if a panel is difficult to find.

See [Map point telemetry](Map-Point-Telemetry) for illustrated point selection and status readings, [History and trips](History-and-Trips) for route selection, and [Vehicle Catalog](Vehicle-Catalog) for status-card field selection.
