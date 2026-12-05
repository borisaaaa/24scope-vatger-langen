# VATGER Langen Radar style for 24Scope

A userscript by **boris020** that makes [24Scope](https://24scope.zedruc.net) look like the VATSIM Germany **Langen Radar (EDGG)** profile in EuroScope with TopSky.

> **Langen Radar only.** This preset recreates the Langen Radar sector profile (EDGG approach and centre, lower airspace) and the matching TWR/GND look. It is not a copy of the Rhein Radar, Maastricht Radar, Bremen or München profiles, and it is not an official VATSIM Germany product.

**[Install the script](https://raw.githubusercontent.com/borisaaaa/24scope-vatger-langen/main/24scope-vatger.user.js)** (you need Tampermonkey first, see below)

<!-- auto:version -->
<!-- /auto:version -->

## Latest changes

<!-- auto:changelog -->
<!-- /auto:changelog -->

Older versions are listed under [Releases](https://github.com/borisaaaa/24scope-vatger-langen/releases).

## What this is

It is a userscript: a small file that your browser runs on top of the 24Scope page. It changes how things are shown and how the mouse works on tags. What 24Scope sends to the server stays the same, apart from the stand that the script can fill in for you (see Using it).

- A light grey radar, as in the Langen Radar profile (the **VATGER Langen** colour theme)
- Tags coloured by state: black when you have the aircraft, blue inside your airspace, pink outside it. The position symbol and history dots have the same colour
- Langen Radar tags:

  ```
  V                     squawk indicator (7000 = V, 7700 = EMRG ...) and warnings
  GEC8371 DFAS H 29     callsign, sector indicator (blue), wake L/H/J (orange), ground speed
  108 ↓10 090 25L       level, climb rate (grey), cleared level, arrival runway (green)
  N217 22 H030 XFL      IAS, assigned speed, assigned heading, exit level
  ```

- Hovered tag: type, wake and "+", grey placeholders for the empty items, destination, heading flown and SID or STAR
- Ground tags as in TWR PHX: dark blue departures (callsign and runway, type), olive arrivals (callsign and stand, type). Hovered: wake, SID and scratchpad
- Light airport maps, faint aircraft icons on the ground in the colour of the tag
- Departure and arrival lists in the light TopSky colours: RWY, SID and CLMB in green, a black box in the C column, aSSR grey or yellow
- Ground statuses STBY, SUG, PBG, TXG, ALU and DEP
- QDM as in TopSky (bearing°/distance/minutes), with double-click and hold
- Light TopSky menus and value lists, with Free under More

The script is made by boris020, not by the 24Scope developers and not by VATSIM Germany. 24Scope changes often, and a large update can break parts of the script until it is adjusted.

There are also a [Dutch vACC version](https://github.com/borisaaaa/24scope-dutch-vacc) and a [VATUK NODE version](https://github.com/borisaaaa/24scope-vatuk) of this script. Use only one of them at a time: switch the others off in Tampermonkey. If more than one is on, only the first one runs.

## What you need

- A desktop browser: Chrome, Edge, Firefox or another browser that supports extensions
- The [Tampermonkey](https://www.tampermonkey.net) extension (free)

## Install

1. Install Tampermonkey from https://www.tampermonkey.net or from the extension store of your browser.
2. Chrome and Edge only: allow Tampermonkey to run scripts. Open the extensions page (`chrome://extensions` or `edge://extensions`), open the details of Tampermonkey and switch on **Allow user scripts**. If you do not see that switch, switch on **Developer mode** at the top of the extensions page instead. Without this step the script is installed but never runs.
3. Click **[Install the script](https://raw.githubusercontent.com/borisaaaa/24scope-vatger-langen/main/24scope-vatger.user.js)**. Tampermonkey opens a page with the script name and version.
4. Click **Install**.
5. Open https://24scope.zedruc.net, or reload the tab if it was already open.

The page loads slightly slower than normal, because the script reloads 24Scope with its changes applied.

## Check that it works

- The radar background is light grey and the airport maps are light.
- The theme list in the 24Scope settings contains a theme named **VATGER Langen**, and it is selected.
- Tags you have assumed are black, others blue or pink.

For a full report, press F12, open the **Console** tab and reload. A block that starts with `[VATGER Langen] patch report` lists every change as `ok` or `FAILED`.

## Using it

| Action | What it does |
| --- | --- |
| Right-click the callsign | Opens the aircraft menu. Hover **More** for Free, STAR, XFL, ARC, RMK and FPL |
| Right-click level, speed, heading or rate | Opens the list of values (CFL, ASP, AHDG, ARC) |
| Double-click on the map and hold | QDM: bearing, distance and minutes. Let go and the line is gone. Hold Alt for a line that stays |
| Hold the left button on the heading item | Shows the assigned heading line, or the route when no heading is assigned |
| Hold Ctrl | Shows the route of the aircraft under the cursor |
| Click the box in the C column | Clearance received (the box turns black) |
| Hover a tag and press F | Opens the flight plan |

**Stand.** A departure that stands still on the ground without a status gets the stand it stands on, read from the stand numbers on 24Scope's airport map. As ground or delivery the stand is saved and other controllers see it. As observer 24Scope does not allow that, so the stand is only shown in grey in your own departure list.

**Squawk.** In the departure list the assigned squawk is grey when the pilot has set it and yellow when not. This needs the pilot's code from 24Scope Pilot. Without it the squawk stays black.

**Observers.** As observer you cannot assume aircraft. Right-click a callsign in the air and choose **Assume**, or hover the tag and press A or Tab, to show that tag as assumed on your own screen. Nothing is sent to the server.

## Settings

All settings are at the top of the script, in the block that starts with `const SETTINGS = {`. Each line has a short explanation behind it.

1. Open the Tampermonkey dashboard and click the script name to open the editor.
2. Change a value, for example `true` to `false`.
3. Press Ctrl+S to save, then reload 24Scope.

These tables are generated from the script with every release, so they always match the current version.

The colours and options of the Langen Radar style are in the `vatger: {` part of the settings:

<!-- auto:vatger-settings -->
<!-- /auto:vatger-settings -->

The general settings, shared with the other versions:

<!-- auto:settings -->
<!-- /auto:settings -->

An update replaces the whole file, so settings you changed go back to their defaults. Note your changes before you update.

## Updating and removing

**Update.** Tampermonkey checks for a new version by itself. To update at once, open the Tampermonkey dashboard, tick the script and choose **Check for userscript updates**, or click the install link again. Reload 24Scope afterwards.

**Switch off for a moment.** Click the Tampermonkey icon while you are on 24Scope and switch the script off, then reload.

**Remove.** Open the Tampermonkey dashboard and click the bin icon behind the script. To remove the colour theme as well, pick another theme in the 24Scope settings.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Nothing changes after installing | Chrome and Edge: check step 2 of Install. Check that the script is switched on in Tampermonkey, then reload |
| Nothing changes, and another version of the script is installed | Switch the other version off in Tampermonkey and reload. Only one can run |
| White or black page | Wait 15 seconds. The script then loads the normal 24Scope once without its changes. Reload to try again |
| One feature stopped working after a 24Scope update | The script needs an update. Press F12, open the Console and look for lines marked `FAILED` in the patch report |
| The stand is not filled in | As observer it is only shown in grey. Type `__standDebug()` in the console and send the result with your bug report |

## Found a bug?

Contact **@boris020**. Include what you did, what happened, and the lines from the patch report in the Console if any of them say `FAILED`. A screenshot helps.

## Credits

Made by boris020, built with Claude (Anthropic). Based on the public Langen Radar description of VATSIM Germany; colours and layout only, no files from their package.
