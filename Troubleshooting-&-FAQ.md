# Troubleshooting & FAQ

## Build Errors

**`fatal error: Arduino.h: No such file or directory`**  
> Compile with the Arduino core or use `arduino-cli compile`.

**`text overflowed by N bytes`**  
> Reduce `MaxDepth`, strip Serial prints, or shrink lookup tables.

## Performance Questions

**Why is the AI slow at depth 5?**  
> Each extra ply multiplies nodes by the branching factor. Try iterative deepening with a time cutoff.

*(Transposition tables are not supported on 2 KB RAM targets.)*
