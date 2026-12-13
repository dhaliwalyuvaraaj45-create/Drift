# Drift

Drift sets your iPhone's GPS location from the iPhone itself: drop a pin anywhere on the map, or follow a route at walking, cycling or driving speed. After a one-time setup it needs no computer.

## Based on StikDebug

Drift is a modified version of [StikDebug](https://github.com/StikDebug/StikDebug) by Stephen and the StikDebug contributors, licensed under the GNU Affero General Public License v3.0. Drift is licensed under the same terms; see [LICENSE](LICENSE). The upstream original is at https://github.com/StikDebug/StikDebug.

Changes in Drift (December 2026):

- renamed to Drift, with its own bundle ID (`com.drift.location`), icon and accent colour;
- the map (location simulation) is the home screen; the tab bar has only Location and Settings;
- restyled map cards, pin and route line;
- **Arrive by**: pick the time you should reach the destination, and the route is stretched or squeezed to arrive then, keeping faster main roads faster than town streets; playback follows a fixed timetable so long trips arrive on time;
- **Flying (via airports)** travel mode: drives the fastest road route to the airport nearest the start, waits 45 minutes, flies the great-circle path at airliner speed (about 830 km/h), waits 20 minutes after landing, then drives to the destination;
- a build workflow that produces an unsigned `Drift.ipa` on GitHub Actions.

## Requirements

- iPhone on iOS 17.4 or later, with Developer Mode on.
- A pairing file for the iPhone (made once on a computer with iloader, or on-device on iOS 27 and later).
- The [sing-box MT](https://apps.apple.com/app/sing-box-mt/id6785326793) app with the Loopback profile.
- A sideloading tool such as iloader, SideStore or AltStore to install and refresh the app.

## Build

Push to `main`, or run **Build Drift IPA** from the Actions tab. The unsigned `Drift.ipa` is attached to the run as an artifact. Install it with iloader or SideStore, which sign it with your Apple ID.

## Install and use

1. Install `Drift.ipa` with iloader (or SideStore).
2. On the iPhone: Settings → General → VPN & Device Management, trust your Apple ID.
3. Open Drift → Settings → Import Pairing File, and pick your pairing file.
4. In Drift → Settings → Set Up Loopback VPN, then start the Loopback profile in sing-box MT.
5. Open the map, tap a spot and press Simulate, or switch to route mode.

Apps installed with a free Apple ID must be refreshed every 7 days. Some apps and games ban accounts that use simulated locations.
