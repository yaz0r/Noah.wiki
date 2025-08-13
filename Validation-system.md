Because it is very easy to introduce bugs that make the decompiled game diverge from the original version, a validation system was implemented to catch such divergences and bugs.  

When started in validation mode, the game will try to connect to a local PCSX-Redux running the original game (this is done over GDB). If one is found, validation is enabled and the game will now run in lockstep with its original in the emulator.  

From that point on, the game function as follow:
* The game will run ahead while the emulator is paused
* When a checkpoint is reached in the game code, the game will set a breakpoint in the emulator the equivalent location
* The game pauses execution, while the emulator is now running until the previously set breakpoint
* The game is informed the emulator reached the breakpoint via GDB. The emulator is now paused
* The game is free to inspect the memory of the paused emulator, comparing the game-state with its own copy
* If any discrepancies are detected, an assert is triggered
* The whole process restart until the next checkpoint is reached in the game code

In practice, a few things need to be synchronized manually:
* The inputs are pulled from the emulator side each frame, the means both the emulated original and decompiled version react to inputs from the emulator
* The vsync counter and derived variables (mostly the played time variables) are kept manually in-sync at the beginning of the frame too.

To prevent polluting the code with validation checkpoints, an interception system was implemented to trigger checkpoints at various places in the game loop, while being non-intrusive to the code itself. This is only supported for Windows X64 builds for now.