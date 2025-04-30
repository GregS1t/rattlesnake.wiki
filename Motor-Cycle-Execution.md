# Motor cycle execution - Overview
 A cycle is defined as a sequence of back-and-forth motor movements:

- It moves a certain number of steps in one direction,
- Pauses (dwell time),
- Then moves back (or continues in the same direction depending on mode),
- Repeats this process for a defined number of cycles.

# ⚙️ User Inputs in the GUI

From the Motor > Cycle Tab, the user sets:
- `Number of cycles`: how many times the movement pattern should repeat.
-Number of steps: how far the motor should move in each direction.

    Dwell time: pause duration between movements.

    Cycle type:

        Up: always move forward,

        Down: always move backward,

        Up/Down: alternate directions (forward and backward).

    Record at start: checkbox to start the interferometer stream automatically during cycling.