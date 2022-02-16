# Welcome to the C-GDY-SAC wiki!
This is a command-line program to generate adsorption calculation models and `castep` seed files for SAC-graphdiyne (SAC-GDY), and currently working for the CO2RR C2 pathway.

The program parses, constructs and combines molecule and lattice models from input `.msi` (the Cerius<sup>2</sup> format) files. The program will export `.msi` and `castep` seed files (including `.cell`, `.trjaux`, `.kptaux`, `.param` for `Geometry Optimization` and `DOS` tasks) and other necessary files. 

It can be easily ported for other chemical reaction systems by modifying the necessary definitions in `Adsorbate` and `Lattice`, such as the `coordination sites` on `Lattice` and `Adsorbate` and coordination schemes.

## Code Structure
The structure of the source code is as follows:
- Maths operations
  - `my_maths`
- Database for elements and adsorbates
  - `database/database.h`
  - `database/lattice_database.h`
  - `database/ads_database.h`
- Model parser and constructor
  - `atom`
  - `molecule`
  - `lattice`
  - `parser`
  - `assemble`
- `castep` seeds generator
  - `cell`
- A task distributing system to loop over combinations of all metal elements, adsorbates, and ways to place the adsorbates
  - `tasks`
- Miscellaneous functions to make file-system operations easier
  - `misc`

