# Great Lakes Ice Analysis

A menu-driven C program that analyzes Great Lakes ice concentration data for 2023 and 2024.

**C · File I/O · Data parsing · Data analysis**

## Features

| Menu option | What it does |
|:---:|---|
| 1 | Calculates 2023 and 2024 average ice concentration for each lake and the Great Lakes total |
| 2 | Shows the lakes with the highest and lowest values for each year, using preset averages |
| 3 | Finds each lake's peak ice concentration, with the year and day it occurred |
| 4 | Exports one data file per lake for plotting, for example with gnuplot |
| 5 | Exits the program |

Lakes covered: Superior, Michigan, Huron, Erie, Ontario and St. Clair.

## Input data

The program reads `ice_data23_24.txt` from the folder it is run in. Each data row is whitespace-separated:

```
year day superior michigan huron erie ontario st_clair gl_total
```

## Build and run

```bash
gcc great_lakes_ice.c -o great_lakes_ice
./great_lakes_ice
```

On Windows, run `great_lakes_ice.exe`.

## Output files

Option 4 creates `Sup.txt`, `Mich.txt`, `Huron.txt`, `Erie.txt`, `Ont.txt` and `St.Clr.txt`. Each line holds `day, concentration`.

## Known limitations

- The averages used by option 2 are written into the code rather than calculated from the data file.
- The exported files do not include the year.

## Author

**Ridika Tabassum**
