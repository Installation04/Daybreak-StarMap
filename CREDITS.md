# Credits and sources

Daybreak Star Map, version 1.6.1.

This file mirrors the app's About sheet (the ⓘ button). If the two differ, the About sheet in the shipped page is the one to fix.

## Creators

- **Faber**
- **Tacitus**

## Halo

Halo © Microsoft Corporation. The Daybreak Star Map was created under Microsoft's [Game Content Usage Rules](https://www.xbox.com/en-US/developers/rules) using assets from Halo, and it is not endorsed by or affiliated with Microsoft. Non-commercial.

## Lore

- **Project Daybreak Wiki**, https://daybreak.miraheze.org/, CC BY-SA 4.0. Where an object has a wiki article, its opening lines are quoted as the overview, attributed and linked in the panel.
- **Daybreak charts**: the Human Sphere chart (2565), the ONI Project LEVIATHAN Spinward strategic map (2576), the Siakar Expanse chart, the Covenant Sphere heatmap (1,000 ly grid), and the Daybreak galaxy map ("The Milky Way / Project LEVIATHAN", Tacitus, 2021) for the Halo Array. Where a chart and a wiki page disagree, the map follows the chart.

## Star catalogues

- **Augmented Tycho-HYG (AT-HYG) v4.0**, David Nash (astronexus), https://codeberg.org/astronexus/athyg, CC BY-SA 4.0. 354,212 of the 5,589,167 stars in the field, the named-star list and the HIP, HD, HR, Gliese, Bayer, Flamsteed, Tycho-2 and Gaia DR3 designations come from it. AT-HYG is itself compiled from Hipparcos and Tycho-2 (ESA), Gaia DR3, the Henry Draper catalogue, the Yale Bright Star Catalogue, the Gliese-Jahreiss catalogue and the IAU star names. The Hipparcos distance switch in Settings uses the HYG parallaxes carried in the same catalogue. Shipped as app/stars.wasm, app/starids.wasm and app/starcls.wasm.
- **Gaia Catalogue of Nearby Stars (GCNS)**: Gaia Collaboration, Smart, R. L., et al. 2021, A&A, 649, A6, "Gaia Early Data Release 3: The Gaia Catalogue of Nearby Stars", via the CDS VizieR catalogue J/A+A/649/A6. The 279,819 faint stars and brown dwarfs within 100 pc that AT-HYG does not carry, with their Gaia EDR3, 2MASS and CATWISE names, come from it. The 863 brown dwarfs (767 typed by SIMBAD, 96 candidates by colour and absolute magnitude) are drawn and typed as such. This is Gaia data, licensed CC BY-NC 3.0 IGO, so it is for non-commercial use only. Shipped as app/stars2.wasm, app/starids2.wasm and app/starcls2.wasm.
- **Gaia DR3 shell**: Gaia Collaboration, Vallenari, A., et al. 2023, A&A, 674, A1, "Gaia Data Release 3: Summary of the content and survey properties", queried from the ESA Gaia Archive, https://gea.esac.esa.int/archive/ (gaiadr3.gaia_source). The 4,955,136 stars between 100 and 400 pc (326 to 1,304 ly) brighter than G = 17, with parallax over error above 5, that neither AT-HYG nor GCNS carries. Each is placed by its Gaia DR3 parallax; V is derived from G and BP-RP by a fit on the stars the catalogues share; they carry their Gaia DR3 source id and no other designation. The data is licensed CC BY-NC 3.0 IGO, so it is for non-commercial use only. Shipped as app/gaia.wasm to app/gaia10.wasm and app/starcls3.wasm.
- **Star classes**: read from the AT-HYG and SIMBAD spectral types, SIMBAD object types and the GCNS white-dwarf probability where they exist; otherwise derived from colour and absolute magnitude against the map's own Hertzsprung-Russell diagram, with boundaries fitted on the typed stars (agreement with catalogue types: 91 to 94% main sequence, 78 to 82% giants, 92 to 99% white dwarfs; spectral letter within one class 98 to 99%). Shipped as app/starcls.wasm, app/starcls2.wasm and app/starcls3.wasm. If a catalogue gives a star's type but not its colour, the map uses the typical colour for that type (2,469 stars).
- **SIMBAD**: This research has made use of the SIMBAD database, operated at CDS, Strasbourg, France (Wenger, M., et al. 2000, A&AS, 143, 9). Every other identifier a star carries, its object type, and the adopted parallax that places each star within 100 pc (Gaia DR3, Gaia DR2, Hipparcos or Gliese-Jahreiss, whichever SIMBAD adopts) come from a SIMBAD extract taken on 23 September 2026.
- **2MASS**: Two Micron All Sky Survey, Skrutskie, M. F., et al. 2006, AJ, 131, 1163 (names as carried by GCNS).
- **CATWISE2020**: Marocco, F., et al. 2021, ApJS, 253, 8 (names as carried by GCNS).
- **Gaia**: Credit: ESA, Gaia DPAC. This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

## Deep-sky data

- **Globular clusters**: Harris, W. E. 1996, AJ, 112, 1487 (2010 edition), https://physics.mcmaster.ca/~harris/mwgc.dat
- **Supernova remnants**: Green, D. A. 2024, "A Catalogue of Galactic Supernova Remnants (2024 October version)", Cavendish Laboratory, Cambridge; Green, D. A. 2025, Journal of Astrophysics and Astronomy, 46, 14. Distances from the papers named in each remnant's panel.
- **Local Group galaxies**: McConnachie, A. W. 2012, AJ, 144, 4, "The Observed Properties of Dwarf Galaxies in and around the Local Group", with later discoveries from Wikipedia (CC BY-SA 4.0).
- **Nebulae, molecular clouds and open clusters**: positions and distances from Wikipedia (CC BY-SA 4.0) and the papers named in each object's panel, with Gaia distances where they exist.
- **Constellation figures**: Stellarium "modern" sky culture, CC BY-SA 4.0, drawn between the Hipparcos stars at their real 3D positions.
- **Galactic plane grid**: after the NASA/JPL-Caltech (R. Hurt) annotated Milky Way diagram; computed, not traced.
- **Sol**: planetary positions from the JPL approximate Keplerian elements (Standish, J2000 ± 2 centuries).
- **Star display names**: cross-checked during the build against taiyin-star-catalog-lite by RedSC1 (MPL-2.0); no code from it ships.

## System designer references

- **Main-sequence and brown dwarf stars**: Pecaut, M. J. & Mamajek, E. E. 2013, ApJS, 208, 9, and E. Mamajek, "A Modern Mean Dwarf Stellar Color and Effective Temperature Sequence", version 2022.04.16 (https://www.pas.rochester.edu/~emamajek/EEM_dwarf_UBVIJHK_colors_Teff.txt): temperature, luminosity, radius and mass by spectral type.
- **Habitable zone**: Kopparapu, R. K., et al. 2014, ApJL, 787, L29, with the coefficients from the authors' own calculator.
- **Planet mass from radius**: Chen, J. & Kipping, D. 2017, ApJ, 834, 17 (the central relation only).
- **Gas giant mass from radius**: Fortney, J. J., Marley, M. S. & Barnes, J. W. 2007, ApJ, 659, 1661, table 4 (4.5 Gyr, 9.5 AU, 25 Earth-mass core).
- **Solar System masses**: JPL Solar System Dynamics, planetary and satellite physical parameters (ssd.jpl.nasa.gov); Ceres from Park, R. S., et al. 2016, Nature, 537, 515; Eris from Brown, M. E. & Schaller, E. L. 2007, Science, 316, 1585; Haumea from Ragozzine, D. & Brown, M. E. 2009, AJ, 137, 4766.
- **Dwarf planet axes**: Haumea from Ortiz, J. L., et al. 2017, Nature, 550, 219. Eris from Holler, B. J., et al. 2021, arXiv:2009.13733 (Dysnomia's orbit) and Bernstein, G. M., et al. 2023, arXiv:2303.13445 (its day). Makemake is an estimate made for this map from its moon's positions in Bamberger, D. 2025, arXiv:2509.05880, and it falls in the range given by Parker, A. H., et al. 2016, arXiv:1604.07461.
- **Orbit spacing**: Chambers, J. E., Wetherill, G. W. & Boss, A. P. 1996, Icarus, 119, 261.
- **Stable moon orbits**: Domingos, R. C., Winter, O. C. & Yokoyama, T. 2006, MNRAS, 373, 1227.
- **Frost line**: Hayashi, C. 1981, Progress of Theoretical Physics Supplement, 70, 35.
- **Stable orbits in binaries**: Holman, M. J. & Wiegert, P. A. 1999, AJ, 117, 621 (doi:10.1086/300695).
- **Stable triple stars**: Mardling, R. A. & Aarseth, S. J. 2001, MNRAS, 321, 398.
- **Black holes**: the Schwarzschild and Kerr solutions as given in any general relativity text, and Bardeen, J. M., Press, W. H. & Teukolsky, S. A. 1972, ApJ, 178, 347 (doi:10.1086/151796), for the innermost stable orbit.
- **Forerunner presets**: the Project Daybreak Wiki, https://daybreak.miraheze.org/, CC BY-SA 4.0; the pages are named in each preset's panel.
- Subgiants, giants, supergiants, white dwarfs, neutron stars, Wolf-Rayet and carbon stars and protostars use typical values for their class, marked as approximate. Every surface in the designer is procedural, made for this project.

## Art

- **Planet textures**: Solar System Scope, https://www.solarsystemscope.com/textures/, CC BY 4.0 (Mercury, Venus, Earth day/night/specular, Moon, Mars, Jupiter, Saturn and rings, Uranus, Neptune).
- **Moon and dwarf-planet textures**: Io, Europa, Ganymede, Callisto, Enceladus and Pluto from NASA 3D Resources, https://github.com/nasa/NASA-3D-Resources (NASA/JPL-Caltech), free and without copyright under NASA's media usage guidelines. Resized to 1024x512 and no-data gaps filled with the local mean colour.
- **Holograms**: any body without a public texture, and every constructed system, is drawn as a hologram placeholder.
- **Galaxy, nebula and cluster rendering**: procedural, made for this project. The Halo rings are procedural models.
- **Star light**: each star is drawn as a Gaussian core with a wing and a halo, using the profile from Moffat, A. F. J. 1969, A&A, 3, 455. The code was written for this map.
- **App icon**: made for this project.

## Software

- three.js r170, MIT, https://threejs.org/
- Desktop shell: Tauri 2 with its opener, dialog, fs and persisted-scope plugins (MIT or Apache-2.0), https://tauri.app/
- Fonts: Inter (Rasmus Andersson), Chakra Petch (Cadson Demak), IBM Plex Mono (IBM), SIL Open Font Licence 1.1, bundled from fontsource 5.3.0; licence texts in app/fonts/.
