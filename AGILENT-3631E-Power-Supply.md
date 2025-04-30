# ⚡ AGILENT 3631E Power Supply — Overview

The GUI enables connection, control, and automated voltage cycling using an Agilent 3631E power supply, typically via a **USB-to-GPIB** or **USB-to-Serial** adapter using the `PyVISA` library. In our case, we have a **USB-to-GPIB** (blue?) connector.

The GUI provides two primary modes:
- Jog Mode: manually set or increment voltage.
- Cycle Mode: execute voltage sweeps with dwell times and optional return to $V_{min}$.

## 🔌 Core Functionality
### 💾 Code Reference

All logic is in the class:

```python
class GuiPioneersMainWindow(QtWidgets.QMainWindow)
```

|Function | Purpose|
|-- | --|
| actionConnect_agilent() | Connect to Agilent device |
| agilent_apply_new_param() | Apply Vmin/Vmax/Vstep from GUI |
| agilent_apply_new_setup() | Change voltage mode (+25V, -25V, etc.) |
| agilent_run_jog_style() | Apply user-set voltage |
| agilent_jog_add_voltage() | Add jog step to current voltage |
| agilent_jog_sub_voltage() | Subtract jog step |
| agilent_stop_jog_style() | Stop jog by setting voltage to 0 |
| agilent_run_cycle_style() | Called on "Start Cycle" |
| agilent_run_cycle_command() | Executes the voltage sweep |
| agilent_stop_cycle_style() | Stops the voltage cycle safely |


### 🔄 Voltage Cycle Logic

#### 1. User connects device
→ actionConnect_agilent() attempts rm.open_resource()
→ sets mode with INST P25V, N25V, etc.

#### 2. User configures voltage cycle

→ via GUI:
      - $V_{min}$, $V_{max}$
      - $V_{step}$
      - Dwell times
      - "Back to Vmin" option

These are read into `self.agilent_param_dict`.

#### 3. User clicks “Start Cycle”
- triggers `agilent_run_cycle_style()`
- creates a worker thread that calls `agilent_run_cycle_command()`
- begins streaming data and sending voltage commands:
```python 
self.agilent_instance.write(f"VOLT {voltage}")
```

#### 4.Data collection and logging

- Voltage and timestamps are stored in:
```python 
self.agilent_position_vec["voltage"]
self.agilent_position_vec["datetime"]
```
- If recording is enabled: logs to a .csv file.

#### 5. User can interrupt the cycle
- Calls `agilent_stop_cycle_style()`
- Stops streaming and closes file if open.

### 💡 Special Features
- Automatically starts interferometer recording if “Record at Start” is checked.
- Graph updates are handled in `timerEvent()` method (shared with motor).
- Real-time plotting of voltage vs time using `pyqtgraph`.
