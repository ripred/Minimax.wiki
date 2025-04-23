# Troubleshooting & FAQ

## Build Errors

**`fatal error: Arduino.h: No such file or directory`**  
> Compile with Arduino core or use `arduino-cli compile`.

**`text overflowed by N bytes`**  
> Reduce `MaxDepth` or strip Serial prints.

## Performance Questions

**Why is the AI slow at depth 5?**  
> Each extra ply multiplies nodes by the branching factor. Try iterative deepening.

**Can I add transposition tables?**  
> Yes—allocate a hash table and call it in your `GameLogic`.
