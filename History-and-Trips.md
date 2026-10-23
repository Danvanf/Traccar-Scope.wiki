# Trips: days, routes, tags, and notes

**Trips** combines the former History navigator and separate trip window. The hierarchy is **year → month → day → trips**; opening a day reveals its trips in place.

## Find and open a trip

1. On a wide screen, use the floating **Trips** panel. On a phone, choose **Trips** in the bottom navigation.
2. Expand the year and month you need. Older months load when opened; a failed month offers **Retry**.
3. Choose a day to expand or collapse its trips. The day summary shows trip count, distance, duration, maximum speed, and event count.
4. Choose a trip row to display its route and load its metadata. Its highlight distinguishes it from the other trips.
5. Scroll below the day's trip rows for the selected trip's tags, notes, and any detected events.

![One Trips panel containing months, days, and nested trips](https://raw.githubusercontent.com/wiki/Danvanf/Traccar-Scope/images/02-history.png)

Use the refresh icon beside **Trips** to reload history. On a phone, use **Expand** for the full list and **Map** to return to the route; **Reduce** restores the shared view. On a wide screen, drag the heading to move Trips or its lower resize handle to change its height.

## Graph a day, a trip, or a selection

Each day has its own graph icon beside its summary. Each trip also has a graph icon. These open telemetry for that specific day or trip.

To combine days and individual trips:

1. Choose **Select** to reveal day and trip checkboxes.
2. Check a day to include all its trips, or expand a day and check individual trips. You can combine choices across days.
3. A partially checked day indicates that only some of its trips are included. Adjust its trip checkboxes as needed.
4. Choose **Graph selected** to open the combined selection.
5. Choose **Done** to leave selection mode.

![Day and trip checkboxes with a partial day selection](https://raw.githubusercontent.com/wiki/Danvanf/Traccar-Scope/images/27-trips-selection.png)

See [Telemetry graphs](Telemetry-Graphs) for fields, zoom, export, and sharing.

## Understand trip details and notifications

A trip row identifies its vehicle, start and end times, duration, distance, maximum speed, and event count. Selecting the row also selects its route on the map.

**Notifications** shows stored events for the current range or day. Selected-trip details can also show detected events. Labels such as **traccar** and **calculated** distinguish their sources. On a phone, reach Notifications through **More → Notifications**.

## Add tags and notes

1. Select a trip and wait for its metadata to load.
2. Scroll beneath that day's trip list.
3. To attach an existing label, choose it under **Add Tag**, then choose **Add**.
4. Enter context in **Trip Notes**, then choose **Save Notes**.

![Selected-trip tags and notes within the unified Trips panel](https://raw.githubusercontent.com/wiki/Danvanf/Traccar-Scope/images/03-trip-notes.png)

Choose **Save Notes** before leaving an edited note. Administrators create reusable labels in **Settings → Trip Tags**, with an optional vehicle scope and color. See [Trip Tags](Trip-Tags) for that workflow.
