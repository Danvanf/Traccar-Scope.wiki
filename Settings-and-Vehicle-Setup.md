# Settings and vehicle setup

Choose the gear on the map to open **Settings**, then expand a section. Some controls require administrator access.

![Settings sections](https://raw.githubusercontent.com/wiki/Danvanf/Traccar-React/images/05-settings.jpg)

## General

General contains **API Base URL**, **Traccar React API Base URL**, Traccar connection credentials, **Poll Interval (ms)**, **Realtime Hours**, **Movement Threshold (m)**, **Display Units**, **Theme**, and **Device Source**.

![API connection fields; account details are outside the capture](https://raw.githubusercontent.com/wiki/Danvanf/Traccar-React/images/16-general-redacted.jpg)

The Traccar API and Traccar React API are separate services. Deployments using a reverse proxy commonly use `/api` and `/traccar-react-api`; follow the values supplied for your installation. Traccar React API sign-in is separate from the Traccar connection credentials.

Polling controls refresh frequency, realtime hours controls the lookback window, and movement threshold affects route-distance filtering and fallback trip detection. Display units selects Imperial or Metric; theme offers Auto, Light, and Dark.

## Vehicle Catalog and assignments

1. Expand **Vehicle Catalog**.
2. Choose an existing vehicle under **Edit vehicle**, or select **New vehicle**.
3. Enter its name, VIN, year, make, model, and notes as appropriate.
4. Choose its **Device Protocol Profile** and **Traccar Device**.
5. Check **Effective From**, then choose **Save Vehicle** when ready.

The catalog vehicle and the Traccar tracker are separate records. **Current Device Assignments**, inside Vehicle Catalog, shows their current mapping. Choose **Refresh Assignments** to refresh it. Assignment dates affect which vehicle owns historical trips; review them carefully when hardware changes vehicles.

The field **checkbox** controls visibility on the Vehicle Status card. The adjacent **switch** controls map point popups. Choose **Save Status Card Fields** to save those preferences.

The illustrated [Vehicle Catalog guide](Vehicle-Catalog) covers the vehicle form, assignments, and both field controls.

**Email sender for this vehicle** can override the default sender mailbox. A blank override uses the default configured under Email Alerts.

## Speed Bands, Named Places, and Trip Tags

- **Speed Bands** configures per-vehicle speed ranges and colors. Save with **Save Speed Bands**.
- **Named Places** defines reusable locations and their matching radius, with global or vehicle scope. This version enters radii in yards. It also supports start, finish, and split-point track roles; see [Named Places and track markers](Named-Places-and-Track-Markers).
- **Trip Tags** defines reusable classification labels and colors. Apply labels from a selected trip's **Add Tag** control.

See [Trip Tags](Trip-Tags) for creating labels and applying them to trips.

## Protocol profiles

**Device Protocol Profile Editor** translates tracker attributes into useful field labels, units, and conversions. A profile can be shared by multiple vehicles. See the [profile editor walkthrough](Device-Protocol-Profile-Editor).

## Accounts, alerts, and provider imports

**Users and Groups** manages application access. **Email Alerts**, **SMS Alerts**, and **SMS Test** configure communication features. **Bouncie REST Import** provides provider connection and import controls. Test sends and imports perform actions beyond viewing settings; review their destination or date range before running them.

Button names and persistence behavior can vary between deployed versions. Use the save control shown for the section you are editing.
