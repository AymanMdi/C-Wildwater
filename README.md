# 💧 C-Wildwater

Data processing tool for a water distribution network, written in C with a Bash wrapper. It reads a large data file describing plants, sources and pipes, stores it in AVL trees for fast lookups, and produces two kinds of results:

- **Histograms** of plant volumes: max capacity (`max`), treated volume (`real`) or captured volume (`src`), drawn with GnuPlot (top 10 and bottom 50 plants)
- **Leak analysis** for a given plant: the command, the filtered network graph and the output file are in place, but the final loss calculation was not finished (the function returns a placeholder value)

Team project, computer science module at CY Tech (Pré-Ing 2). Supervised by Eva Ansermin and Romuald Grignon.

## Build

```bash
make         # builds the wildwater executable
make clean   # removes objects, executable and generated .dat / .png files
```

## Usage

Everything goes through `main.sh`, which checks the arguments, compiles if needed, runs `wildwater` and times the run.

```bash
./main.sh <data_file.dat> <command> <option>
```

**Histograms**

```bash
./main.sh c-wildwater_v3.dat histo max
./main.sh c-wildwater_v3.dat histo real
./main.sh c-wildwater_v3.dat histo src
```

For each mode, the script writes `vol_<mode>.dat`, a CSV sorted in reverse alphabetical order, and two charts: `vol_<mode>_top10.png` and `vol_<mode>_bot50.png`.

**Leaks** (unfinished, see above)

```bash
./main.sh c-wildwater_v3.dat leak "Facility complex #RH400057F"
```

The result is appended to `leaks.dat`.

## Code structure

| File | Role |
| :--- | :--- |
| `main.sh` | Entry point: argument checks, build, run, timing, GnuPlot charts |
| `main.c` | Reads the command and calls the right module |
| `parser.c` | Reads the input data file |
| `avl.c` | AVL tree (balanced binary search tree) |
| `factory.c` | Plant data and volume computations |
| `histogram.c` | Histogram data export |
| `leaks.c` | Leak analysis for a plant (unfinished) |

The full project report (French) is in `Rapport_projet_info.pdf`.
