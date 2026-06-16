# Logic Simulator

A simple C++ digital logic simulator that models signals, gates, and event-driven propagation.

## Features
- AND and OR gate simulation
- Event-based signal updates
- Trace logging for signal changes

## Build
```bash
cmake -S . -B cmake-build-debug
cmake --build cmake-build-debug
```

## Run
```bash
cmake --build cmake-build-debug --target Logic_simulator
./cmake-build-debug/Logic_simulator
```

## Notes
- Requires a C++20 compiler
- Uses CMake for build configuration
