# VATGER Langen Radar style for 24Scope

A userscript by **boris020** that makes [24Scope](https://24scope.zedruc.net) look like the VATSIM Germany **Langen Radar (EDGG)** profile in EuroScope with TopSky.

> **Langen Radar only.** This preset recreates the Langen Radar sector profile (EDGG approach and centre, lower airspace) and the matching TWR/GND look. It is not a copy of the Rhein Radar, Maastricht Radar, Bremen or München profiles, and it is not an official VATSIM Germany product.

**[Install the script](https://github.com/borisaaaa/24scope-vatger-langen/releases/latest/download/24scope-vatger.user.js)** (you need Tampermonkey first, see below)

<!-- auto:version -->
Current version: **1.2.15**
<!-- /auto:version -->

## Latest changes

<!-- auto:changelog -->
**1.2.15**

- Works again with the new 24Scope build: the site is now split into several files, and every one of them is patched
- Tag box, ground tags, sector lines, heading tool and heading lines fitted to the changed drawing code of 24Scope

**1.2.14**

- Flown-heading line (hold AHDG): the heading actually flown is now a cyan dashed line with long dashes

**1.2.13**

- Own font: no longer squeezed too narrow (customFontWidth 1.0 by default), so a real EuroScope font keeps its own width. Lower customFontWidth to narrow a wide font again

**1.2.12**

- Sector indicator (SI) as in Langen: the short code of the station that has the track, or the next station / frequency while you have it (the earlier version put this only in the VATUK build by mistake)

**1.2.11**

- Sector indicator: shows the short code of the station that has the track (IBCC_CTR -> BCC), or the next station while you have it; the next frequency appears next to it during a handoff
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
3. Click **[Install the script](https://github.com/borisaaaa/24scope-vatger-langen/releases/latest/download/24scope-vatger.user.js)**. Tampermonkey opens a page with the script name and version.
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
| Setting (inside `vatger`) | Default | What it does |
| --- | --- | --- |
| `assumed` | `'#000000'` | tags you have assumed (and transfer initiated) |
| `notified` | `'#0F78C8'` | tags in your airspace that you have not assumed (notified / coordinated) |
| `unconcerned` | `'#C87DAA'` | tags outside your airspace |
| `optional` | `'#8C8C8C'` | grey items: climb rate, values not set yet, items shown only while hovered |
| `sectorIndicator` | `'#0F78C8'` | SI: next sector / unit (short code like BCC) |
| `runway` | `'#008C00'` | confirmed arrival runway |
| `warning` | `'#FAA200'` | L / H / J wake category, warnings |
| `sqi` | `'#9B9B00'` | squawk indicator line |
| `groundDep` | `'#2840B0'` | departure ground tags (blue) |
| `groundArr` | `'#6B6B3A'` | arrival ground tags (olive) |
| `groundStatusLabels` | `{ SU: 'SUG', PB: 'PBG', TX: 'TXG', ALU: 'ALU', DEP: 'DEP' }` | Ground status names (24Scope's own value is still what is sent). STBY = no status; DEICE has no 24Scope status. |
| `groundStatusNone` | `'STBY'` |  |
| `listColumns` | `(several values, see the script)` | Departure / arrival lists: light TopSky window, black text, the route items in green. |
| `groundIcon` | `'#000000'` |  |
| `sectorLines` | `'#9A9A9A'` |  |
| `qdmColor` | `'#3C7A3C'` | QDM / measuring line and its label (TopSky: 275°/8.7/3') |
| `headingColor` | `'#3C7A3C'` | heading tool and heading line |
| `groundColorMap` | `{ '#353535': '#D1D1D1', '#0e0e0e': '#C2C2C2', '#4e4e4e': '#B4B4B4' }` | Airport ground map as at Frankfurt: grass #E3E3E3, taxiways and aprons #D1D1D1, runways #B4B4B4, buildings #C2C2C2. 24Scope colour (as the console lists it, see below) -> Frankfurt colour. Fill this in from the console line "[VATGER Langen] ground map colours" (zoom in on an airport, wait 30 seconds, press F12). |
| `groundIconAlpha` | `0.35` |  |
| `autoStand` | `true` | fill in the stand of a departure standing still on the ground, from the stand numbers on the airport map |
| `standLocalTest` | `false` | TEST only: show the found stand as a real (black) value in your own departure list, without sending anything to the server. For checking that the stand finder works while you are observing. Leave false in normal use |
| `standMaxDistance` | `8` | how far (in airport map units) an aircraft may be from the stand number |
| `groundImageFilter` | `'invert(1) hue-rotate(180deg)'` | makes 24Scope's dark airport pictures light (null = leave them dark)      // aircraft icons on the ground: faint, in the colour of the tag |
| `autoGroundColours` | `true` | Until that is filled in: dark grey fills (24Scope's dark ground map) are made light automatically, the darkest as taxiway / apron, the middle ones as buildings, the lightest as runway. false = leave 24Scope's colours. |
| `speedDigits` | `2` | ground speed in the tag as 26 (= 260 kt); 3 = 260 |
| `transitionLevel` | `70` | below FL070 levels show as an altitude (A48) |
| `popupRows` | `11` |  |
| `groundTagFontScale` | `1.0` | ground tag text the same size as the airborne tags |
<!-- /auto:vatger-settings -->

The general settings, shared with the other versions:

<!-- auto:settings -->
| Setting | Default | What it does |
| --- | --- | --- |
| `tagStyle` | `EDITION` | the tag layout: 'dutch' (Dutch vACC EuroScope), 'vatuk' (VATSIM UK NODE) or null (24Scope's own layout) |
| `vatuk` | `(several values, see the script)` | VATUK NODE style (tagStyle 'vatuk'): colours of the tags, the radar symbol, the history trail and the vSMR-style ground tags. |
| `vatger` | `(several values, see the script)` | VATGER Langen Radar style (tagStyle 'vatger', TopSky COOPANS): light grey radar, tags coloured by state. |
| `assumedColor` | `'#ACE8C0'` | tags you have assumed (inside your FIR); null keeps the 24Scope colour |
| `unassumedInFirColor` | `'#FFFFFF'` | tags inside your FIR that you have not assumed; outside your FIR keeps the 24Scope green |
| `sectorItemColor` | `'#E8E8E8'` | white next-sector / frequency item on line 1 |
| `selectedBox` | `true` | EuroScope style: a thin box (in the tag colour) around the tag of the SELECTED aircraft; a hovered tag gets no box and no grey background |
| `hoverBlipColor` | `'#FFFFFF'` | the position symbol and history dots of the tag under the cursor light up in this colour; null = no change |
| `hoverLingerMs` | `600` | the hovered (detailed) tag stays this long after the cursor leaves it |
| `sectorLines` | `{ color: '#4D6948', dash: [6, 5] }` | dashed sector lines; null keeps the 24Scope white lines |
| `transitionAltFt` | `3000` | a cleared level below this shows as an altitude (A015) instead of a flight level (015) |
| `clam` | `false` | CLAM (cleared-level) warning in the tag; set true to turn it on |
| `clamColor` | `'#F2E04A'` | yellow CLAM warning |
| `clamThresholdFt` | `300` | CLAM when this far from the cleared level and not moving towards it |
| `customFont` | `true` | drag a font file (.ttf / .otf) onto the 24Scope page to use it for the tags, lists and menus; it is kept in this browser only. Drag another one to replace it; false = 24Scope's own font |
| `customFontWidth` | `1.0` | radar text in your own font takes this much of its normal width (1 = the font's own width, best for a real EuroScope font). Below 1 narrows a wide font by taking space out between the letters, so they keep their shape |
| `customFontSharp` | `true` | radar text in your own font is put on whole pixels, which makes it sharper |
| `customFontCrisp` | `0.5` | edges of GROUND tag text in your own font: 0 = soft (browser), 1 = hard pixels like EuroScope, in between = sharper but smooth |
| `customFontCrispAir` | `0.2` | the same for AIRBORNE tags and other radar text (smaller text looks blocky sooner, so softer by default) |
| `customFontCrispLevel` | `0.42` | the middle of the edge: how much of a pixel the letter must cover to count as letter (lower = bolder letters) |
| `installTheme` | `true` | add this script's colour theme ("Dutch vACC" or "VATUK NODE") to 24Scope's theme list |
| `selectThemeOnce` | `true` | switch to that theme the first time (you can change it again in 24Scope) |
| `euroscopeWindows` | `true` | EuroScope-style list windows, and the tag lists / menus in the TopSky colours |
| `callsignMenuRightClickOnly` | `true` | the aircraft menu opens with a RIGHT click on the callsign only; a left-click does nothing, so double-clicking a ground callsign just expands the tag |
| `callsignMenuMore` | `true` |  |
| `menuFree` | `true` | a "Free" item under More in the aircraft menu: does the same as Release |
| `autoStand` | `true` | Stand (departure list): fill in the stand of a departure standing still on the ground, read from the stand numbers on 24Scope's airport map. Works in every style. As ground / delivery it is saved and shared; as observer it is only shown in grey on your own screen. |
| `standMaxDistance` | `8` | how far (in airport map units) an aircraft may be from a stand number |
| `standLocalTest` | `false` | TEST only: show the found stand as a value in your own list, nothing sent to the server (for checking while observing). Leave false in normal use |
| `siStationCode` | `true` | sector indicator: show the short code of the station that has the track (IBCC_CTR -> BCC), or the next station while you have it |
| `siFrequency` | `true` | show the next frequency next to that code during a handoff (BCC 128.600) |
| `callsignMenuMoreItems` | `['STAR', 'XFL', 'ARC', 'Status', 'Stand', 'Runway', 'SID', 'Scratchpad', 'Flight plan']` | Items of the aircraft menu that go under "More" (24Scope's own labels); everything else stays on top. |
| `callsignMenuLabels` | `{ 'Scratchpad': 'RMK', 'Flight plan': 'FPL', 'Mark': 'Highlight', 'Unmark': 'Highlight' }` | Shorter EuroScope names for some items (24Scope label -> shown label). |
| `remarkDot` | `true` | show a remark with a leading dot (.B35) instead of 24Scope's slash (/B35), in the tags and in the lists |
| `tagPlaceholders` | `false` | false: the empty XFL / ARC / STAR / RMK items are NOT shown in the hovered tag (set them from the aircraft menu, under More); true: show them in the tag as 24Scope does |
| `euroscopeValueLists` | `true` | CFL / ASP / AHDG / ARC / XFL lists as in EuroScope: narrow, callsign and list name on top, CA / VA instead of ILS at the bottom |
| `valueListWidth` | `80` | width of those lists in pixels (24Scope: 130) |
| `popupKeepOnScreen` | `true` | tag lists and menus are moved up / left so they stay above the Windows taskbar and inside the screen |
| `popupRows` | `11` | rows in 24Scope's tag lists and menus before they scroll (24Scope: 9) |
| `groundTagFontScale` | `1.15` | text of tags on the ground this many times the 24Scope tag font size (Interface > tag font size); 1 = the same size as in the air |
| `groundTags` | `true` | EuroScope EHAM-style ground tags: callsign only, double-click the callsign to expand (see buildGround) |
| `groundDepColor` | `'#51A8FF'` | departures on the ground: blue callsign |
| `groundArrColor` | `'#F2D35E'` | arrivals on the ground: yellow callsign |
| `groundTextColor` | `'#FFFFFF'` | rest of a ground tag |
| `groundStatusLabels` | `{ SU: 'STUP', PB: 'PUSH', TX: 'TAXI', DEP: 'DEPA' }` | Names shown for 24Scope's ground statuses (the value sent to other controllers stays 24Scope's own). |
| `groundStatusNone` | `'NSTS'` | name of the "no status" choice in the STS list (24Scope: Clear) |
| `groundStatusHidden` | `['ALU']` | 24Scope statuses left out of the lists (still shown when an aircraft already has one) |
| `groundIconColor` | `'#FFFFFF'` | aircraft icons on the ground (turn on 'aircraft icons' in 24Scope's radar settings) |
| `ctlColor` | `'#35D07F'` | green CTL (cleared to land) in the tag |
| `lndColor` | `'#8A968F'` | grey LND item in the hovered tag; click it to clear the aircraft to land |
| `headingTool` | `(several values, see the script)` | Heading line (double-click on a blip) in color, QDM / measuring line (double-click on the map) in qdmColor. Crosshair = TopSky-style black plus with a thin white rim and slightly rounded tips. |
| `headingHold` | `true` | hold the left mouse button on the AHDG field: on a heading the extended heading line, otherwise 24Scope's own route display (the one Ctrl shows) |
| `headingHoldColor` | `null` | colour of that line; null = the same green as the radar track lines |
| `headingHoldAssignedWidth` | `1.5` | thickness of the solid assigned-heading (AHDG) line |
| `headingHoldTolerance` | `5` | degrees: hide the dashed flown-heading line once it is this close to the assigned heading |
| `headingAssignedColor` | `'#19E6E6'` | Dutch vACC: colour of the solid assigned-heading (AHDG) line (cyan, as on the radar picture). VATUK and VATGER keep their own assigned colour |
| `headingFlownColor` | `'#19E6E6'` | the heading actually flown: colour of its dashed line, used in every edition (cyan) |
| `headingFlownDash` | `[14, 7]` | dash pattern of that flown-heading line: long dashes with a short gap |
| `headingFlownWidth` | `1.5` | thickness of the flown-heading dashed line |
| `valueListRightClickOnly` | `true` | the CFL / ASP / AHD / ARC / XFL lists open with the RIGHT mouse button only; a left-click on those items does nothing (dragging the heading for a vector still works) |
| `previewAssume` | `true` | observer-only VISUAL preview: right-click the callsign and pick Assume (or hover the tag and press A / Tab) to show its tag as assumed, and Release to undo. Sends nothing to the server. |
| `observerMenus` | `true` | show the right-click aircraft menu (assume / vector / direct-to ...) even as observer; its Assume drives the preview, nothing is sent to the server. |
| `keybinds` | `true` | keyboard shortcuts while the cursor is over a tag |
| `keyAssume` | `['a', 'tab']` | hover a tag + press to toggle preview-assume (mint / white) |
| `keyFlightplan` | `['f']` | hover a tag + press to open its flightplan window (experimental) |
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
