# v2c_oss

An open-source converter from a **physical (post-route) Verilog netlist** to
**CDL**, for use as a standalone step in a staged LVS flow.

> Status: **M1 complete in code, M2 in progress.** Flat and hierarchical
> netlists convert to Calibre CDL, with pin order taken from the library, buses
> bit-blasted and `assign` merged. Not yet: escaped names such as
> `\u_core/q_reg`, constants (`1'b0`), unconnected pins (`.QN()`) and
> `supply0`/`supply1` — each stops the run with a located "not supported yet"
> error. M1's acceptance check, Calibre reading the output of a real design, is
> still open. Details in [docs/roadmap.md](docs/roadmap.md).

## What it is for

In a staged LVS flow, extraction, netlist conversion and comparison are three
separate steps with three inspectable artifacts. Comparators such as netgen and
KLayout can read structural Verilog directly and convert it internally — which
is convenient right up to the moment LVS fails, because then a translation bug
and a real mismatch look exactly the same.

This tool makes that step a file you can open, grep and diff.

The input is the netlist written at the end of the P&R flow, with power and
ground already present. Supply inference, RTL and SystemVerilog are explicitly
out of scope — see [docs/scope.md](docs/scope.md).

## Running it

Python 3.8 or newer (check with `python3 --version`); no dependencies, nothing
to install. Get the code — `git clone`, or *Code → Download ZIP* on GitHub,
which unpacks as `v2c_oss-master/` — and run the `v2c` script at its top level:

```
python3 /path/to/v2c_oss-master/v2c convert design.v.gz -s all.cdl -o design.cdl
```

- The netlist and libraries may be gzipped; that is detected from the content,
  not the name.
- `-s` is required in practice: it is where pin order comes from (see Usage).
- If `python3` is older than 3.8, call a newer one by name, e.g. `python3.8`.
- Equivalent without the script, with the `src/` directory on `PYTHONPATH`
  (`env` keeps it working in csh/tcsh):
  `env PYTHONPATH=/path/to/v2c_oss-master/src python3 -m v2c convert ...`
- If you can install packages, `pip install --user /path/to/v2c_oss-master`
  gives a plain `v2c` command instead.

On a real post-route netlist, the run may still stop at one of the constructs
listed under Status, with its `file:line:column`. Nothing is written in that
case, so it is safe to try.

## Usage

```
v2c convert design.v -s stdcells.cdl -s macros.cdl -o design.cdl
v2c convert top.v.gz block1.v.gz block2.v.gz -s all.cdl -o top.cdl
```

When the hierarchy is split across files — a top level and its blocks — give
all of them; they are read as one design, and a module defined twice is an
error.

Verilog connections are named, CDL connections are positional, so the library
CDL is not optional: it is where the pin order comes from.

- `-s FILE` is read for pin order and written into the output as
  `.INCLUDE "FILE"`, as v2lvs does. The path is written exactly as given, so
  pass an absolute one if the comparator runs from another directory.
- `-lsp FILE` is read for pin order only and not included, as v2lvs `-lsp` —
  for libraries the rule deck already pulls in.
- `.INCLUDE` lines inside a library are followed, so a single file listing all
  CDLs works:

  ```
  * all.cdl
  .INCLUDE "/pdk/stdcells.cdl"
  .INCLUDE "/pdk/macros.cdl"
  ```

  `v2c convert design.v -s all.cdl -o design.cdl` then reads both, and the
  output contains just `.INCLUDE "all.cdl"`.

Buses are bit-blasted: a bus port becomes one `.SUBCKT` pin per bit, in the
order its range is written, and `d[3]` is written `d<3>`. A library bus pin is
recognized by its spelling in the `.SUBCKT` header, `A<1> A<0>` or `A[1] A[0]`,
and read as `A[1:0]`: a Verilog connection to `A` fills it from the highest
index down.

Libraries are searched in command-line order. Within one library (a file and
everything it includes), duplicate cell definitions must have identical pin
lists. For each cell instantiated under the selected top, different pin lists
across libraries are an error if any definition is included via `-s`. Otherwise,
the first library that defines the cell supplies its pin order.

The top module is inferred when exactly one module is not instantiated by any
other; otherwise name it with `--top`. On any error nothing is written, and the
message carries `file:line:column`.

Only the Calibre flavor is enabled for now (`--flavor calibre`, the default);
netgen and KLayout follow in M3. The Calibre flavor rejects nets in the same
subcircuit whose CDL names differ only in case. Flavor details are in
[docs/flavors.md](docs/flavors.md).

## Documentation

| | |
|---|---|
| [docs/scope.md](docs/scope.md) | what this converts, and what it deliberately does not |
| [docs/architecture.md](docs/architecture.md) | pipeline, IR, why the parser is hand-written |
| [docs/flavors.md](docs/flavors.md) | Calibre / netgen / KLayout output differences |
| [docs/test-plan.md](docs/test-plan.md) | the test suite, case by case |
| [docs/roadmap.md](docs/roadmap.md) | milestones |

## Development

```
pip install -e ".[dev]"
pytest
```

## License

Apache-2.0.
