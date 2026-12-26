# Data licence

Daybreak Star Map, version 1.6.0.

The map's data comes from several sources, and each part keeps the terms of the source it came from. From version 1.6.0 each star file holds the stars of one catalogue and has the licence shown below. The exception is the SIMBAD entries in some of those files, which keep SIMBAD's terms (see further down).

| Files | What they hold | Licence |
|---|---|---|
| Placement data in `app/index.html` (the `window.STARS`, `window.DAYBREAK`, `window.DATA`, Covenant, route, region and Halo Array records) and the CSV and JSON exports | Daybreak systems, worlds, routes and regions, and the named stars from AT-HYG | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `app/stars.wasm`, `app/starids.wasm`, `app/starcls.wasm` | The 354,212 stars from AT-HYG v4.0, their identifiers and classes | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `app/stars2.wasm`, `app/starids2.wasm`, `app/starcls2.wasm` | The 279,819 stars from the Gaia Catalogue of Nearby Stars, their identifiers and classes | [CC BY-NC 3.0 IGO](https://creativecommons.org/licenses/by-nc/3.0/igo/), non-commercial use only |
| `app/gaia.wasm` to `app/gaia10.wasm`, `app/starcls3.wasm` | The 4,955,136 stars of the Gaia DR3 shell and their classes | [CC BY-NC 3.0 IGO](https://creativecommons.org/licenses/by-nc/3.0/igo/), non-commercial use only |

The app includes Gaia data, so you may only use and share the app as a whole for non-commercial purposes. If you want to use Gaia data commercially, ask ESA first (data.licences@esa.int).

Twenty-three Covenant systems in the placement data stand on real catalogue stars. If one of those stars comes from Gaia, its position and Gaia identifier are Gaia data and keep Gaia's terms.

## Credit to give

- For the placement data and the AT-HYG files: "Daybreak Star Map by Faber, from the Project Daybreak Wiki and charts by Tacitus, AT-HYG and SIMBAD, CC BY-SA 4.0".
- For the Gaia files: "Credit: ESA, Gaia DPAC", with the Gaia acknowledgement in CREDITS.md.

The placement data derives from the Project Daybreak Wiki (https://daybreak.miraheze.org/, CC BY-SA 4.0) and the Daybreak charts by Tacitus. AT-HYG is by David Nash (https://codeberg.org/astronexus/athyg, CC BY-SA 4.0) and is itself built partly on Gaia DR3.

SIMBAD (CDS, Strasbourg) supplied identifiers and object types in both `starids` files and the adopted parallaxes behind some positions within 100 pc in `stars.wasm`. SIMBAD is offered under the Open Database Licence (ODbL), and those entries keep its terms.

## What was changed

To make the star files, the catalogues were filtered and matched to one another, and the positions converted to light years from the galactic centre. Each star was given a display colour and a class, and the result was packed into binary files. They end in `.wasm` only so that web hosts will serve them. They are data, not programs.

## Scenario files

Scenario files made with the map carry a licence field, CC BY-SA 4.0 by default, so contributed scenarios can be merged into the Daybreak data on the same terms. Systems designed with the map are part of the scenario file and carry its licence.

## Code

The map's code is separately licensed under MIT (see LICENSE). Third-party images and catalogues keep their own terms, listed in CREDITS.md.
