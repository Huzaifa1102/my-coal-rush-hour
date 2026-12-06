# COAL taxi pickup and delivery game

A Windows x86 assembly game built with MASM and the Irvine32 library. Despite the historic repository name, the implementation is a timed grid-based taxi game: drive around a 35×70 map, collect passengers, deliver them, avoid traffic/obstacles, and try to earn a high score. Sound effects and a local leaderboard are included.

## Requirements

- Windows with Visual Studio C++/MASM build tools.
- The Irvine32 library and include files configured in the project environment.
- The `.wav` assets and `leaderboard.txt` in the working directory at runtime.

Open `Projectcopy.sln` in Visual Studio, confirm the MASM/Irvine include and library paths for your installation, choose the x86/Win32 configuration, and build. Run from the project directory so the relative sound and leaderboard paths resolve.

## Controls

- Arrow keys move the taxi.
- Space picks up or drops off a passenger.
- `P` pauses and resumes.

The game keeps scores in `leaderboard.txt`; it may update that file during play. `save.dat` is a project data file. Keep a backup if you want to preserve local scores.

## Project files

- `i240050_AI-B_HuzaifaMudassar_CoalProject.asm` — game logic, map, timing, scoring, sound, and leaderboard.
- `Projectcopy.sln` / `Projectcopy.vcxproj` — Visual Studio project.
- `*.wav` — sound effects.

This project targets the original Windows/Irvine32 classroom environment. The checked-in solution is not a portable Linux build.
