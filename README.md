# Daybreak Star Map

Version 1.6.1.

A GPU-accelerated 3D star map of the Project Daybreak universe, laid over the real Milky Way: the Human Sphere and the Covenant Sphere, their slipspace routes and a route calculator with the revised CODEN drive figures, the Halo Array and the Ark, and a field of 5,589,167 catalogue stars, each with a spectral and evolution class, with the nebulae, clusters and Local Group galaxies around them. Built by Faber and Tacitus.

Scenarios. The map can hold a scenario: a separate file of factions, designated stars and new fictional stars laid over the canonical charts, which stay unchanged. Scenarios save to Documents\Daybreak Star Map by default and export to CSV. Contributions to Daybreak can be sent as scenario files.

System designer. Any star can be given a system of its own: stars, planets, moons, belts, comets, Oort clouds, stations and megastructures, placed by realistic orbits or anywhere you like. Designs save in the scenario file, and the built-in systems can be copied and reverted.

Version 1.6.1 is mostly fixes. Planets lean the right way again: with the system plane levelled, their orbits had been turned flat but their axes and moons hadn't. That puts Sol's planets back at their real angles and tidies up the moons in the other built-in systems, along with Installations 02 and 04. You can now change the axial tilt on a copy of Sol as well. Pluto turns the right way, and Haumea and Eris use measured axes, with an estimate for Makemake. Slip lanes are measured along their bends, so a leg's length changes as you drag one, and the calculator uses the same figure. Space elevators only stand on planets and moons, up to 5 degrees either side of the equator, and a station's Model is now just how it looks. You can add a star to a lane by typing its name. Regions can be circles or ovals, and can list the systems in them: select a region and they're all marked on the map. In the scenario panel, factions, lanes and regions open for editing where they sit, and each list folds away. The calculator's human navigation is now civilian or military.

Version 1.6.0 gives the stars a new look. How bright a star appears now depends on how much of its light would really reach you, so bright ones glow, faint ones are points, and you can see their colours. If you preferred the old look, or the new one runs slowly, pick Classic under Star look in Settings. When you click a star, a ring now circles it with its distance, brightness, type and worlds written round the outside. The licence notes have been corrected too: the Gaia star files are for non-commercial use only. Each star file now holds the stars of one catalogue, so it's easier to see which licence applies.

Version 1.5.0 let you draw your own slip lanes and regions in a scenario. Click stars in order to draw a lane, and each leg is checked against the drive you pick. A lane is established, proposed or lost, and any lane can count as an established route in the calculator. They're drawn dashed so they can't be mistaken for the charted routes. You can save a calculated route to the scenario and open it again later. A region is a name on the map, with a boundary if you want one. Lanes export as a CSV or as points for Houdini.

Version 1.4.5 let new stars be placed in other galaxies and at any height above or below the plane, by typing, by slider or by clicking the map. Line installations (called Line stations before) can stand on a world's surface as well as orbit it, cities can be marked as destroyed and leave a ruin on the ground, attached stations stand upright, and orbital rings no longer ask for a latitude and longitude they never used.

Version 1.4.4 fixed the system generator: rocky worlds spread out towards the frost line instead of crowding the star, asteroid belts sit in a band inside the first giant instead of filling the whole gap and no longer land on planets already there, and giants round faint red dwarfs are light enough to space out properly. Saved systems don't change, but a seed from an earlier version now gives a different system.

Version 1.4.3 answers a round of feedback on the system designer: time controls, a contents list and a camera lock in every system, settings as a tab beside the editor, hologram stations, wrecks, cities, glassed worlds, a rebuilt space elevator and orbital ring, planets and moons that share a centre, synchronous orbits, tidally locked moons, a set number of habitable worlds in the generator, black holes and neutron stars as new stars, a camera that comes right up to small stations, and scenarios that open far faster.

Version 1.4.2 fixed more of the system designer: giant planet masses now follow their size, copies of Sol carry real masses so moons can use worked-out periods, stars set to orbit one another get the right stability checks and share one habitable zone when close, and Settings has a switch for habitable zones.

Version 1.4.1 fixed the system designer: stars that share a centre now nest (a third star goes round the pair, not the main star alone) with checks to match, Lagrange points work for stars and as trojan swarms, the camera keeps following a body after an edit, clicks stay inside the system being edited, night lights work on every rocky world, the space elevator is drawn properly, and orbits can be frozen from Settings, and the generator now fills every star and pair and places more giant planets. Version 1.4.0 added a system generator, binary and multiple stars, Lagrange points, black holes and other exotic objects, Dyson structures, Forerunner presets from the Daybreak wiki, Houdini export of a system and single-system files.

Halo is a trademark of Microsoft Corporation. This is a fan-made, non-commercial work created under Microsoft's [Game Content Usage Rules](https://www.xbox.com/en-US/developers/rules); it is not endorsed by or affiliated with Microsoft.

## Getting the map

**Windows app.** Download the installer from the [Releases](https://github.com/Installation04/Daybreak-StarMap/releases) page (`.exe` is the NSIS installer, `.msi` the Windows Installer package). Windows 10 or 11; the WebView2 runtime is fetched on first install if the machine does not have it. Nothing else is downloaded: the map runs entirely offline.

**In a browser.** Download this repository (the green Code button, Download ZIP), unzip it, and run

    python3 tools/serve.py

then open http://localhost:8080/. A browser will not load the map's binaries from a `file://` URL, so double-clicking `app/index.html` does not work; the little server is the smallest thing that does. Any static file server pointed at `app/` will do the same.

## Layout

    app/            the map: index.html, the star field (stars, starids and starcls.wasm: the AT-HYG stars, their
                    identifiers and classes; stars2, starids2 and starcls2.wasm: the Gaia Catalogue of Nearby Stars;
                    gaia.wasm to gaia10.wasm and starcls3.wasm: the Gaia DR3 shell out to 400 pc),
                    clouds.wasm, tex/, help/, fonts/
    src-tauri/      the desktop shell (Tauri 2)
    tools/          build_release.py (turns a published page into app/index.html), serve.py
    .github/        the release workflow: push a tag like v1.4.0 and the installers appear on a draft release

The page in `app/` is the whole program; the desktop shell only hosts it in the system webview and passes its outbound links to the default browser.

## Building the desktop app yourself

Install [Rust](https://www.rust-lang.org/tools/install) and Node, then

    npm install
    npm run dev      # runs the app
    npm run build    # writes installers to src-tauri/target/release/bundle/

## Sources and credits

Every source is credited in the app's About sheet (the ⓘ button) and listed in [CREDITS.md](CREDITS.md). In short: lore and placements from the [Project Daybreak Wiki](https://daybreak.miraheze.org/) (CC BY-SA 4.0) and the Daybreak charts by Tacitus; stars from [AT-HYG](https://codeberg.org/astronexus/athyg) v4.0 (CC BY-SA 4.0), the Gaia Catalogue of Nearby Stars, a Gaia DR3 shell out to 400 pc (ESA Gaia Archive; Gaia data CC BY-NC 3.0 IGO) and SIMBAD, with 2MASS and CATWISE names; deep-sky objects from Harris (globular clusters), Green (supernova remnants), McConnachie (Local Group) and Wikipedia; constellation figures from Stellarium; planet textures from Solar System Scope (CC BY 4.0) and NASA 3D Resources (public domain); three.js (MIT); fonts under the SIL Open Font Licence.

## Licence

The map's own code (the page's scripts, the desktop shell, the tools) is released under the [MIT Licence](LICENSE). The Daybreak placement data embedded in the page (system positions, routes, regions, the Covenant feature names) and the AT-HYG star files are released under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), matching the wiki and AT-HYG. The Gaia star files are under [CC BY-NC 3.0 IGO](https://creativecommons.org/licenses/by-nc/3.0/igo/), which means non-commercial use only. The app includes them, so the same goes for the app as a whole. [LICENSE-DATA.md](LICENSE-DATA.md) lists the terms file by file. Third-party data and images keep their own terms, listed in CREDITS.md.

## Reporting an error

Distances and positions in fiction are often contradictory. If you have a source that beats the one the map used, the object's panel names what it used; open an issue with the object and the source.
