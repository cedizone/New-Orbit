# Orbit Simulator

**A satellite in motion around the Earth**

## What it is

A simulator that moves a satellite around a turning Earth using gravity and the equations of motion. The picture is a real screenshot of the program.

## The problem it solves

Orbits are hard to picture from a formula. Seeing a satellite fall around the Earth, and watching what happens when its speed changes, makes the idea clear.

## How it works

1. The satellite starts 42,164 km from the center of the Earth, moving at 3,100 m/s. That is a geostationary orbit.
2. Each frame stands for 48 seconds of real time.
3. The program works out the satellite's height and the strength of gravity there, which gets weaker with distance.
4. Gravity is split into a sideways and an up-and-down part, and both change the satellite's speed.
5. The new speed gives the new position, and the frame is drawn.
6. The Earth turns once every 1,800 frames, which is one day.

## What you need

- **Language:** C++
- **Graphics:** OpenGL with GLUT
- **On Windows:** Visual Studio. Open `Orbit.sln`, and the graphics package installs with the project.
- **On a Mac:** Xcode, using the project in the repository
- **On Linux:** g++ and freeglut (`sudo apt install g++ freeglut3-dev`)

## Build it yourself

1. Clone the repository.
2. On Windows or a Mac, open the project file and press Run.
3. On Linux, first run `ln -s satellite.h Satellite.h`, because Linux treats the two names as different files.
4. Then run `g++ -fpermissive *.cpp -o orbit -lglut -lGLU -lGL` and `./orbit`.
5. Try changing the starting speed in `simulator.cpp`. A little slower gives an oval orbit, and much slower brings the satellite down.

## Hardest part

Finding the exact height and speed that keep the satellite above the same spot on the Earth.

## Team

Built with Jason Geppelt for a software design class at BYU-Idaho. The drawing and window code came with the class.

## Main files

- `Orbit.cpp`: starts the window and the simulation
- `simulator.cpp`: moves time forward and draws each frame
- `satellite.cpp`: the satellite
- `physics.cpp`: height, gravity and motion
- `position.cpp`: distances, and the change from meters to pixels
- `testPosition.h`: unit tests for positions

---

More of my work: [ebenezermensah.com](https://ebenezermensah.com/projects/)
