# f22-raptor

`f22-raptor` is an arcade flying game built around an F-22-style aircraft, with the main gameplay implemented in C using SDL and a browser build path through Emscripten (`c/src/main.c`, `c/CMakeLists.txt`). The current game asks the player to hold thrust to stay aligned with a moving ghost path, build score from precision, and avoid crashing into asteroids or drifting too far left (`c/src/game_state.c`, `c/src/wave.c`).

## What it does

- Starts in a waiting state and begins when the player clicks the game canvas (`c/src/game_state.c`, `c/src/main.c`, `c/template.html`).
- Lets the player hold `Space` or `Up` to apply thrust and control altitude (`c/src/main.c`, `c/template.html`).
- Updates score continuously based on how closely the aircraft follows the generated wave/ghost path (`c/src/game_state.c`).
- Ends the run on collision with asteroids or when the plane drifts past the left-side game-over threshold (`c/src/game_state.c`).
- Includes browser UI for a score modal and leaderboard requests to a local backend on port `3000` (`c/template.html`).

## Repository layout

```text
.
├── c/
│   ├── assets/          # audio and font assets used by the C/SDL game
│   ├── src/             # active C gameplay, rendering, audio, and state logic
│   ├── CMakeLists.txt   # CMake build for native and Emscripten targets
│   └── template.html    # browser shell used for the Emscripten build
├── src/                 # Zig prototype / alternate implementation
├── build.zig            # Zig build script for native or web builds
└── index.html           # small HTML loader for WASM experiments
```

## Requirements

### C implementation

- CMake 3.10 or newer (`c/CMakeLists.txt:1`)
- SDL2, SDL2_ttf, and SDL2_mixer for native builds (`c/CMakeLists.txt:40`)
- Emscripten for browser builds (`c/CMakeLists.txt:19`)

### Zig implementation

- Zig
- SDL2 and OpenGL for native builds (`build.zig:50`)
- Emscripten with the `EMSDK` environment variable set for Zig web builds (`build.zig:93`)

<!-- TODO: add exact tested toolchain versions if the project starts pinning them. -->

## Build and run

### C / SDL version

The `c/` directory contains the main gameplay implementation.

#### Native build

```sh
cmake -S c -B c/build
cmake --build c/build
```

The generated target is `f22_game` (`c/CMakeLists.txt:2`, `c/CMakeLists.txt:6`). This repository does not include a checked-in command for launching the native executable after build.

#### Web build with Emscripten

`c/CMakeLists.txt` enables an Emscripten build that emits an `.html` executable, preloads `c/assets` into `/assets`, enables SDL2 and SDL2_mixer, and uses `c/template.html` as the shell (`c/CMakeLists.txt:19-38`).

A typical configure/build flow is:

```sh
emcmake cmake -S c -B c/build
cmake --build c/build
```

The repo already contains one built web output under `c/build/` (`c/build/f22_game.html`, `c/build/f22_game.js`, `c/build/f22_game.wasm`).

### Zig version

The root `build.zig` defines a native executable named `typeroo` and a `run` step (`build.zig:16-18`, `build.zig:68-69`). It also contains a separate WASM path enabled by the `web` option (`build.zig:8-12`, `build.zig:71-127`).

#### Native build

```sh
zig build
zig build run
```

#### Web build

```sh
zig build -Dweb=true
zig build run -Dweb=true
```

For the Zig web build, `EMSDK` must be set because the build script reads it to locate the Emscripten sysroot (`build.zig:93-101`).

## Controls

- Click the canvas to start (`c/src/main.c:34-41`, `c/template.html:573-581`)
- Hold `Space` or `Up` to thrust (`c/src/main.c:43-49`, `c/src/main.c:60-66`, `c/template.html:332`)

## Gameplay notes

- The C version runs at a fixed update step of `1.0f / 60.0f` seconds (`c/src/main.c:75`).
- Window size is `1300x800` in the C implementation (`c/src/config.h:5-6`).
- Score is based on precision relative to the wave path, with higher rates when the player stays closer to it (`c/src/game_state.c:225-254`).
- Game over triggers an explosion, smoke, collision sound, music stop, and game-over sound (`c/src/game_state.c:301-320`).

## Web UI and local services

The browser shell in `c/template.html` includes:

- an in-game score display (`c/template.html:551-563`)
- a click-to-start overlay (`c/template.html:566-581`)
- a submission modal shown on game over (`c/template.html:537-548`)
- leaderboard and score submission requests to `http://localhost:3000` (`c/template.html:400-403`, `c/template.html:452-470`)

Those HTTP endpoints are not implemented in this repository, so the README cannot provide backend setup steps from local files alone.

## Important files

- `c/src/main.c` — SDL setup, input handling, main loop, native vs. Emscripten flow.
- `c/src/game_state.c` — player movement, score calculation, collisions, and state transitions.
- `c/src/wave.c` — ghost-path generation and wave updates used for scoring and movement.
- `c/src/renderer.c` — rendering for the aircraft, background, and effects.
- `c/src/sound.c` — engine, collision, game-over audio, and random music playback.
- `c/CMakeLists.txt` — native and web build configuration for the C version.
- `build.zig` — Zig build configuration for the alternate implementation.

## License

<!-- TODO: no LICENSE file was found in the repository. -->
