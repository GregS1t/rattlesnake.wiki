# Motor cycle execution - Overview
 A cycle is defined as a sequence of back-and-forth motor movements:

- It moves a certain number of steps in one direction,
- Pauses (dwell time),
- Then moves back (or continues in the same direction depending on mode),
- Repeats this process for a defined number of cycles.

## Device documentation : 
It is probably interesting to have a look on the documentation of the motor:
https://www.newport.com/p/8742

This page contains the user manual () hence some python codes to start with.


# ⚙️ User Inputs in the GUI

From the Motor > Cycle Tab, the user sets:
 `Number of cycles`: how many times the movement pattern should repeat.
- `Number of steps`: how far the motor should move in each direction.
- `Dwell time`: pause duration between movements.
- `Cycle type`:
     - `Up`: always move forward,
     - `Down`: always move backward,
     - `Up/Down`: alternate directions (forward and backward).

- `Record at start`: checkbox to start the interferometer stream automatically during cycling.

# 🔁 Execution Logic

Defined in the method:

```python
def motor_run_cycle_command(self, *args, **kwargs)
```

## 🧩 Internal Parameters

parsed from the GUI

```python 
channel     = int(kwargs.get("channel"))        # Motor channel
cycletype   = kwargs.get("cycletype")           # up, down, updown
nbcycle     = int(kwargs.get("nbcycle"))        # Number of full cycles
dwelltime   = int(kwargs.get("dwelltime"))      # Pause time (seconds)
nbstep      = int(kwargs.get("nbstep"))         # Steps per move
```
## 🔄 Control Flow

### 1. Cycle loop: It loops over each cycle:
```python
for motordir in dictdirection[cycletype]:
    for _ in range(0, nbcycle):
        ...
```

### 2. Movement command: The command sent to the motor is:

```python
motorcmd = f"{channel}PR{motordir}{nbstep}"
```

### 3. Recording position and time:

Each movement is timestamped using `datetime.datetime.now().timestamp()` and the current motor position is updated and stored:

```python
self.motor_position_vec["datetime"] = np.append(..., newdatetime)
self.motor_position_vec["pos"] = np.append(..., newpos)
```

### 4. Data Saving: If enabled, data is written to a .csv file:

```python
self.motor_file_instance_writer.writerow((timestamp, position, step_counter))
```

### 5. Display update: The motor's current position is shown on the LCD display:
```python
self.lcdNumberCurrentPos.display(newpos)
```

### 6. Graceful Stop: 
If the user clicks "Stop", a stop_the_motor flag is set to True, which breaks the loop and safely ends the session.



## 📂 Output

Data is recorded in a file named like:

```python
{record_prefix_motor}_YYYY_MM_DD_HH_MM_SS.csv
```

where each line contains 

```sql
timestamp, motor_position, step_count
```


## 🧠 Key Design Points

- The motion logic is **multithreaded** to avoid blocking the UI (Worker class).
- Time and position data are stored in NumPy arrays for real-time plotting.
- Supports **interferometer** synchronization: auto-starts measurement if enabled.