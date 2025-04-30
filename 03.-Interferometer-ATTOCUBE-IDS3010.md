# 📡 Interferometer Measurement — Overview

The **Attocube IDS3010** is used to precisely measure displacement (e.g., of a motorized stage) in picometers, and stream this data in real-time. The GUI controls both initialization and data acquisition, and can record measurements to disk.


## Device documentation

https://www.attocube.com/en/products/laser-displacement-sensor/displacement-measuring-interferometer

As said somewhere else, to have the full control of the interferometer from you python script, you need to buy the right to ATTOCUBE Customer service.



# ⚙️ User-Controlled Workflow in the GUI

From the Interferometer tab, the user can:

- Connect to the interferometer (Ethernet).
- Initialize the system (laser ON, alignment, mode setup).
- Start/Stop measurement (data stream).
- Start/Stop recording (to .aws file).
- Set preferences (sampling rate, file path, axis, labels, etc.).

## 🔄 Execution Logic Summary

Main methods involved:
- `action_connectInterfero()`
- `interfero_init_measurement()`
- `interfero_start_aquisition()`
- `interfero_read_streaming_data()`
- `interfero_record_datastreaming()`

## 🧩 Interferometer Acquisition Process

### 1. Connect:
- Connect to the interferometer via IP using the IDS_IPGP API.
- Enable/disable laser.
- Stop any ongoing measurements (safety).

### 2. Configure:
- Set master axis.
- Set initialization mode (quick/high accuracy).
- Adjust sampling frequency and plot preferences.

### 3. Start Measurement:
- Start internal measurement mode on the interferometer.
- Start a streaming thread (ids_stream.Stream) using the desired frequency.
- Begin a PyQt timer to update the GUI plot.

### 4. Live Streaming:
- A background thread reads displacement data continuously.
- Data is appended to a NumPy array (self.data) and plotted in real-time.

### 5. Recording:
- If recording is started, data is saved to a file (e.g., *.aws) using the ATTOCUBE stream interface.
- File is timestamped and saved in user-defined location.

### 6. Stop:
- User can stop the stream or close the application.
- Recording and streaming threads are terminated.
- Device connection is closed gracefully.

## 📂 Output

- Data saved as .aws (Attocube Wave software format).
- Associated metadata: axis, frequency, time, and labels.
- Optionally, data is synchronized with the motor cycle if recording is enabled during motion.

## 🧠 Design Highlights

- Threaded: streaming and logging run on background threads for GUI responsiveness.
- PyQt Timer: updates the real-time plot at 1ms intervals.
- Real-Time Plotting: uses a sliding buffer (`self.disp_vec`) for continuous display.
- Synchronization: can be triggered automatically when motor or Agilent cycles start.