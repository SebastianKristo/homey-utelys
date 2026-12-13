# Notes for Athom review

Paste the text below into the review notes when submitting the version at
https://tools.developer.homey.app.

---

**Why the app uses the `homey:manager:api` permission**

Smart Outdoor Lights turns the user's existing outdoor lights, from any app, on at dusk and off at dawn:

1. **Lights**: the app lists devices and zones so the user can pick lights, sockets and switches by room, reads their `onoff` state, and writes `onoff` on the selected devices only.
2. **Light sensor (optional)**: reads `measure_luminance` from the one sensor the user selects, to switch on earlier on dark days.

**`homey:manager:geolocation`** is used to calculate sunrise, sunset and dusk for the home.

The app only lists devices in its settings page so the user can choose. No data leaves the local network because of this permission.
