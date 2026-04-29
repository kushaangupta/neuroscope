# NeuroScope

NeuroScope is a viewer for electrophysiological and behavioral data.

This workspace has been adapted to build and run without `sudo`, using a local install under `/local/storage/$USER/programs` and the Qt 5 environment from the `phy` conda environment.

## Requirements

- CMake
- A C++ compiler
- Qt 5 from the `phy` conda environment
- `libklustersshared` built from the source

## Setup

```bash
mkdir build && cd build
cmake .. \
  -DENFORCE_QT4_BUILD=OFF \
  -DCMAKE_INSTALL_PREFIX=/local/storage/$USER/programs/neuroscope \
  -DCMAKE_PREFIX_PATH=/local/storage/$USER/programs/miniforge3/envs/phy:/local/storage/$USER/programs/neuroscope
make -j4
make install
```

## Usage

Run NeuroScope from the fast-disk launcher:

```bash
/local/storage/$USER/programs/bin/neuroscope /path/to/your/data.dat
```

If you are launching it manually in a shell, the launcher already sets the runtime library path for you. The working install lives here:

- Binary: `/local/storage/$USER/programs/neuroscope/bin/neuroscope`
- Shared library: `/local/storage/$USER/programs/neuroscope/lib/libklustersshared.so.2`
- Launcher: `/local/storage/$USER/programs/bin/neuroscope`

## What was changed to make it work

- Switched the build to Qt 5 instead of defaulting to Qt 4.
- Added `Qt5PrintSupport` so `QPrinter` could be found.
- Added include paths for the `libklustersshared` headers installed under `/local/storage/$USER/programs`.
- Replaced the Qt 4 help-viewer dependency with a no-op `slotHanbook()` and disabled the related help dialogs in `prefdialog.cpp` and `propertiesdialog.cpp`.
- Removed the Qt 4-only `QApplication::setGraphicsSystem("raster")` call from `src/main.cpp`.
- Built and installed `libklustersshared` from source and installed NeuroScope into the fast-disk prefix.
- Added a small launcher script so `LD_LIBRARY_PATH` includes the local `libklustersshared` and Qt runtime libraries.

## Notes

- The build still emits some deprecation warnings from the original codebase.
- The GUI may print OpenGL/XDG warnings on startup in some environments, but the program launches successfully.
