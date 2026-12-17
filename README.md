# Aether Trader

C++ trading client for [aether-exchange](https://github.com/gokutheengineer/aether-exchange):
feed handler and market maker. It uses only the exchange's public protocols (FIX and the
SBE market data feed).

## Build

```
cmake -S . -B build && cmake --build build && ctest --test-dir build
```
