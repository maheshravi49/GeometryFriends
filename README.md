# GeometryFriends

GeometryFriends is a Java Swing puzzle game prototype about comparing three game variants and reinforcement-learning approaches. The launcher presents **Existing**, **Proposed**, and **Enhancement** modes. The game itself is rendered in a full-screen AWT canvas.

## Run the packaged application

Install a Java runtime (JDK 8 or newer), then run this from the repository root:

```sh
java -jar dist/GeometryFriends.jar
```

Run it from the repository root because the launcher reads `background.jpg`, `floor.png`, and the mode images from relative paths. The packaged jar and its dependency jars are already in `dist/` and `dist/lib/`.

## Build and run from source

The repository is a NetBeans Ant project. With a JDK and Apache Ant installed, run these commands from the repository root:

```sh
ant run
```

To rebuild the packaged jar:

```sh
ant clean jar
```

The project targets Java 8 bytecode and uses the bundled libraries in `lib/` (`BIM.jar` and `cnn.jar`).

## Controls

- Click the mouse to jump; while grounded, the same click also rotates the character.
- Press **P** to pause, **C** to continue, and **Q** to quit.
- In the launcher, choose a mode. Proposed and Enhancement ask whether to start at level 1 or continue from the saved level.

## Repository map

- `src/ops/UI.java` — desktop launcher and mode selection.
- `src/ops/Game.java`, `GamePanel.java` — game setup, full-screen loop, drawing, movement, and collisions.
- `src/ops/Gamer.java`, `PlayerTracker.java`, `Obstacle.java`, `Target.java`, `Floor.java`, `Camera.java` — player, world geometry, scoring targets, collision handling, and scrolling.
- `src/ops/QLearning.java`, `ConNN.java`, `NeuralNetwork.java`, `SAE.java` — learning and experiment-related code.
- `src/ops/Config.java` — shared mode, level, and runtime settings.
- `data.config` — saved complexity level used to continue a run.
- `nbproject/config.txt` — 3×3 board data used by the Q-learning routine.
- `images/`, `background.jpg`, `floor.png` — launcher and game artwork.
- `src/ops/music/` — audio resources packaged with the application.
- `dataset/` — CNN training and prediction data.
- `build.xml`, `nbproject/` — Ant and NetBeans project configuration.
- `dist/GeometryFriends.jar` — prebuilt application; `dist/lib/` contains its runtime dependencies.

## Current setup status

The packaged application is present. On the machine where this README was prepared, `java` reports that no Java Runtime is installed and Apache Ant is not available, so the application could not yet be launched here. Install a JDK and Ant, then use the run command above.
