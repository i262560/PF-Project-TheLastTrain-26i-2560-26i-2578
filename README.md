# The Last Train - Programming Fundamentals Project (Procedural / No Structs)

CS-1002: Programming Fundamentals (AI & DS)

## Architecture Overview
This project strictly follows primitive procedural programming concepts:
- **No Structs / No OOP**: All variables, game statuses, inventory, and building rooms are stored in primitive types (`int`, `char`, `bool`) and multi-dimensional parallel arrays.
- `include/`: Modular C++ header definitions (`config.h`, `state.h`, `level.h`, `simulator.h`, `physics.h`, `switches.h`, `logger.h`, `util.h`, `viewer_iface.h`).
- `src/core/`: Modular implementation files.
- `data/`: Building map (`building.txt`) and configuration (`initial-state.txt`).
- `out/`: Runtime save states (`savegame.txt`) and session summary reports (`game_summary.txt`).
- `docs/`: Blueprint diagrams (`Project_Diagram.jpg`) and documentation.

## Build Instructions (g++ C++17)
```bash
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
./last_train
```
Team

26i-2560 and 26i-2578 (Zainab Tasleem and Rabia Bilal)

Running the Simulation
Build the project with the command above (it compiles with no warnings).
Run ./last_train (Windows PowerShell: .\last_train) from the project folder. The program reads data/building.txt and data/initial-state.txt using relative paths, so it must be started from the project folder. The out/ folder must exist.
Enter a starting floor (1-5) and room (1-4). An invalid or walled-in room is rejected.
Type one command letter at the > prompt:
Key	Action
M	Move (asks for the target floor, then the target room)
I	Inspect the room (reveals clue digits)
C	Collect an item (asks for the item symbol)
U	Use an item (asks for the item symbol)
K	Enter the 3-digit cabinet code
S / L	Save / load the game (out/savegame.txt)
B	Show the building map
O	Show the objectives checklist
Q	Quit

Invalid actions are rejected and cost no Energy or Time. When the game ends (victory, defeat, or quit), the final report is written to out/game_summary.txt.

Verifying Deterministic Output

The same starting state and the same commands always give the same results. The scripted command list data/test_input_1.txt feeds the commands to the game, so no one has to type them.

Windows (PowerShell):

cmd /c "last_train < data\test_input_1.txt > out\run1_log.txt"
Copy-Item out\game_summary.txt out\summary_run1.txt
cmd /c "last_train < data\test_input_1.txt > out\run2_log.txt"
Copy-Item out\game_summary.txt out\summary_run2.txt
fc.exe out\run1_log.txt out\run2_log.txt
fc.exe out\summary_run1.txt out\summary_run2.txt



Both comparisons report no differences (FC: no differences encountered on Windows, no output from diff on Linux). The output files contain no dates or random values.

Design Notes
Map parsing: loadBuildingMap() reads each floor as two lines of the ASCII drawing. The label line gives the door, window, locked door, or wall between rooms (horizontalConn). The line below gives the item symbols in each room (roomEntities, with counts in entityCounts).
Validation: every file stream is checked after opening, array indexes are range-checked, user input is checked before it changes any state, and validateStartingRoom() rejects an invalid or walled-in start room.
State: the game state is kept in plain variables and arrays and is saved and loaded in a fixed order.